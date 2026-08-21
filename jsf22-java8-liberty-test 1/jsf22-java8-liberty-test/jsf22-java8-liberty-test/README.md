# Jakarta Faces 4.0 + Java 21 Liberty Compatibility Test

## 1. Project Purpose

This is a small, self-contained **Java EE 7 / Jakarta Faces 4.0** web application built
specifically to test whether the **exact same WAR file** can be deployed,
without any modification, to both:

1. **Open Liberty**
2. **IBM WebSphere Liberty**

The application intentionally avoids any Jakarta EE 9/10/11 (`jakarta.*`)
APIs and any vendor-specific (IBM or Open Liberty) APIs in application code,
so it stays fully portable between the two runtimes.

## 2. Technology Versions

| Component        | Version                              |
|-------------------|---------------------------------------|
| JDK                | 8                                     |
| JSF                | 2.2 (`jakarta.faces.*`, Mojarra 2.2.x via Liberty's `jsf-2.2` feature) |
| Servlet            | 3.1                                    |
| CDI                | 1.2                                    |
| JSP                | 2.3 (available if needed by JSF)       |
| Packaging          | WAR                                    |
| Build tool         | Maven                                  |
| Target servers     | Open Liberty, IBM WebSphere Liberty    |

No `jakarta.*` imports are used anywhere in this project. All APIs are
`javax.*`.

## 3. Prerequisites

- **JDK 8** installed and on your `PATH`
- **Apache Maven** 3.6+ installed
- **Open Liberty** installed separately (not included in this project)
- **IBM WebSphere Liberty** installed separately (not included in this project)

This project ships only application source, Maven configuration, Liberty
`server.xml` files, and documentation. It does **not** bundle either Liberty
runtime — you provide/install those yourself.

## 4. Required JDK

Java 21 (a JDK matching `1.8.x`, e.g. `1.8.0_xxx`, or a Java 21-compatible
distribution such as Temurin 8 / OpenJDK 8).

## 5. Maven Setup

Verify Maven is installed and pointing at a JDK 8 (or JDK 8-compatible)
installation:

```
mvn -version
```

The output should show a Java version starting with `1.8`.

## 6. How to Verify Java 21

```
java -version
```

Expected output resembles:

```
java version "1.8.0_XXX"
Java(TM) SE Runtime Environment (build 1.8.0_XXX-bXX)
Java HotSpot(TM) 64-Bit Server VM (build 25.XXX-bXX, mixed mode)
```

If `java -version` reports Java 9+ , point `JAVA_HOME` at a JDK 8 install
before building.

## 7. How to Build the WAR

From the project root:

```
mvn clean package
```

On success, Maven produces:

```
target/jsf22-Java 21-liberty-test.war
```

This is the single WAR file you will deploy, unmodified, to both Open
Liberty and IBM WebSphere Liberty.

## 8. How to Run on Open Liberty

1. Create a server (if you don't already have one):
   ```
   <OPEN_LIBERTY_HOME>/bin/server create jsf22test
   ```
2. Copy `liberty/open-liberty/server.xml` to:
   ```
   <OPEN_LIBERTY_HOME>/usr/servers/jsf22test/server.xml
   ```
3. Copy the WAR to the server's `apps` (dropins-free deploy) directory as
   referenced by `server.xml`:
   ```
   <OPEN_LIBERTY_HOME>/usr/servers/jsf22test/jsf22-Java 21-liberty-test.war
   ```
4. Start the server:
   ```
   <OPEN_LIBERTY_HOME>/bin/server run jsf22test
   ```
   (or `server start jsf22test` to run in the background)

See `docs/deployment-guide.md` for full detail, log locations, and what a
successful startup looks like.

## 9. How to Run on WebSphere Liberty

The steps are identical to Open Liberty, just pointed at your WebSphere
Liberty installation instead:

1. `<WAS_LIBERTY_HOME>/bin/server create jsf22test`
2. Copy `liberty/was-liberty/server.xml` to
   `<WAS_LIBERTY_HOME>/usr/servers/jsf22test/server.xml`
3. Copy the WAR to
   `<WAS_LIBERTY_HOME>/usr/servers/jsf22test/jsf22-Java 21-liberty-test.war`
4. `<WAS_LIBERTY_HOME>/bin/server run jsf22test`

See `docs/deployment-guide.md` for full detail.

## 10. Expected URL

```
http://localhost:9080/jsf22/
```

(Both server.xml files configure `httpPort="9080"` and context root
`/jsf22`, matching this URL on either server.)

## 11. Expected Application Behavior

- The page title/heading reads **"Jakarta Faces 4.0 + Java 21 Liberty Compatibility
  Test"**.
- There is a **Name** text field and a **Submit** button.
- After entering a name and clicking Submit, the page displays:
  ```
  Hello, <name>!
  ```
- An **Environment Information** panel shows:
  - Java Version (actual JVM `java.version` from `System.getProperty`)
  - Java Runtime (JVM name)
  - JSF Version: `Jakarta Faces 4.0`
  - Runtime: `Liberty`
  - Application: `Compatibility Test`

Because the Java Version and Java Runtime fields are read live from the JVM
(`System.getProperty("java.version")` / `"java.vm.name"`), you can use them
to visually confirm which JDK each Liberty runtime is actually using,
without changing any code between deployments.

## 12. Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| `mvn clean package` fails with a "release version 8 not supported" style error | Maven is running under a JDK newer than 8 | Set `JAVA_HOME` to a JDK 8 install before running Maven |
| `ClassNotFoundException: jakarta.faces.webapp.FacesServlet` at server startup | The `jsf-2.2` feature is missing/misspelled in `server.xml` | Confirm `<feature>jsf-2.2</feature>` is present and correctly spelled |
| CDI bean not found / `helloBean` unresolved in EL | `beans.xml` missing or `cdi-1.2` feature not enabled | Confirm `WEB-INF/beans.xml` exists and `<feature>cdi-1.2</feature>` is in `server.xml` |
| 404 at `http://localhost:9080/jsf22/` | Context root mismatch, or app not started | Confirm `contextRoot="/jsf22"` in `server.xml` and check server logs for `CWWKZ0001I` (application started) |
| Blank/error page instead of rendered JSF | JSF Project Stage / Facelets misconfiguration | Check `web.xml` context-params, check `messages.log` for Facelets compile errors |
| Works on Open Liberty but not WebSphere Liberty (or vice versa) | Underlying JSF implementation JAR differences between the two runtimes | Document the specific difference in `docs/deployment-guide.md` rather than changing application code to a vendor-specific workaround |

## 13. How to Verify the Same WAR Is Used on Both Servers

1. Build once: `mvn clean package`.
2. Compute a checksum of the WAR, e.g.:
   ```
   sha256sum target/jsf22-Java 21-liberty-test.war
   ```
3. Copy that exact file (do not rebuild) to both:
   - `<OPEN_LIBERTY_HOME>/usr/servers/jsf22test/jsf22-Java 21-liberty-test.war`
   - `<WAS_LIBERTY_HOME>/usr/servers/jsf22test/jsf22-Java 21-liberty-test.war`
4. Re-run `sha256sum` against both deployed copies and confirm all three
   checksums (build output + both deployed copies) match exactly.
5. Load `http://localhost:9080/jsf22/` against each server in turn (stop one
   before starting the other if reusing the same port/machine) and compare
   the **Environment Information** panel's Java Version / Runtime values —
   these will legitimately differ if the two Liberty installs use different
   JDKs, which is expected and useful information, not a bug.

## Project Structure

```
jsf22-Java 21-liberty-test/
├── pom.xml
├── README.md
├── .gitignore
├── src/main/java/com/example/jsf/HelloBean.java
├── src/main/webapp/index.xhtml
├── src/main/webapp/css/style.css
├── src/main/webapp/WEB-INF/web.xml
├── src/main/webapp/WEB-INF/faces-config.xml
├── src/main/webapp/WEB-INF/beans.xml
├── liberty/open-liberty/server.xml
├── liberty/was-liberty/server.xml
└── docs/deployment-guide.md
```
