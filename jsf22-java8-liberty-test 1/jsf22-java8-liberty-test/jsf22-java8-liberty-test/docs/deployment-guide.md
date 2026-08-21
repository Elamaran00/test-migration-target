# Deployment Guide

This guide covers deploying the same `jsf22-java8-liberty-test.war` to both
Open Liberty and IBM WebSphere Liberty.

Build the WAR once, from the project root:

```
mvn clean package
```

Result: `target/jsf22-java8-liberty-test.war`

---

## A. Running with Open Liberty

### Where `server.xml` goes

Create (or reuse) a server named `jsf22test`:

```
<OPEN_LIBERTY_HOME>/bin/server create jsf22test
```

Replace the generated server.xml with the one from this project:

```
cp liberty/open-liberty/server.xml \
   <OPEN_LIBERTY_HOME>/usr/servers/jsf22test/server.xml
```

### Where the WAR goes

Copy the built WAR into the same server directory referenced by
`<webApplication location="...">` in `server.xml`:

```
cp target/jsf22-java8-liberty-test.war \
   <OPEN_LIBERTY_HOME>/usr/servers/jsf22test/jsf22-java8-liberty-test.war
```

### How to start the server

Foreground (useful for watching logs live):

```
<OPEN_LIBERTY_HOME>/bin/server run jsf22test
```

Background:

```
<OPEN_LIBERTY_HOME>/bin/server start jsf22test
```

### How to stop the server

```
<OPEN_LIBERTY_HOME>/bin/server stop jsf22test
```

### How to check logs

```
<OPEN_LIBERTY_HOME>/usr/servers/jsf22test/logs/console.log
<OPEN_LIBERTY_HOME>/usr/servers/jsf22test/logs/messages.log
```

### How to access the application

```
http://localhost:9080/jsf22/
```

### What successful startup should look like

In `messages.log` / console output, look for lines similar to:

```
[AUDIT   ] CWWKZ0001I: Application jsf22-java8-liberty-test started in X.XXX seconds.
[AUDIT   ] CWWKF0011I: The server jsf22test is ready to run a smarter planet.
```

The `CWWKZ0001I` line confirms the application itself deployed successfully;
`CWWKF0011I` confirms the server finished starting.

---

## B. Running with IBM WebSphere Liberty

The process mirrors Open Liberty exactly, since WebSphere Liberty is built
on the same Liberty core and understands the same `server.xml` feature
names (`jsf-2.2`, `cdi-1.2`, `servlet-3.1`, `jsp-2.3`).

### Where `server.xml` goes

```
<WAS_LIBERTY_HOME>/bin/server create jsf22test
cp liberty/was-liberty/server.xml \
   <WAS_LIBERTY_HOME>/usr/servers/jsf22test/server.xml
```

### Where the WAR goes

```
cp target/jsf22-java8-liberty-test.war \
   <WAS_LIBERTY_HOME>/usr/servers/jsf22test/jsf22-java8-liberty-test.war
```

Use the **same WAR file** you copied for Open Liberty (do not rebuild) —
see README.md section 13 for how to confirm this with checksums.

### How to start the server

```
<WAS_LIBERTY_HOME>/bin/server run jsf22test
```

or in the background:

```
<WAS_LIBERTY_HOME>/bin/server start jsf22test
```

### How to stop the server

```
<WAS_LIBERTY_HOME>/bin/server stop jsf22test
```

### How to check logs

```
<WAS_LIBERTY_HOME>/usr/servers/jsf22test/logs/console.log
<WAS_LIBERTY_HOME>/usr/servers/jsf22test/logs/messages.log
```

### How to access the application

```
http://localhost:9080/jsf22/
```

(If you are running both servers on the same machine at the same time,
change `httpPort` in one of the two `server.xml` files to avoid a port
conflict, e.g. `9081`, and adjust the URL accordingly.)

### What successful startup should look like

Same `CWWKZ0001I` / `CWWKF0011I` style messages as Open Liberty, since both
runtimes share the same Liberty kernel and messaging conventions. If
WebSphere Liberty logs a different message ID for the same event, note the
exact message ID here for future reference — do not change application code
to work around it.

---

## Documenting Behavioral Differences

If you observe *any* difference in behavior between Open Liberty and
WebSphere Liberty while using the identical WAR file and equivalent
`server.xml` configuration, record it here rather than adjusting the
application to a vendor-specific API or workaround:

| Observation | Open Liberty | WebSphere Liberty | Notes |
|---|---|---|---|
| *(example)* JSF implementation JAR version | Mojarra 2.2.x (bundled) | *(fill in after testing)* | Both expose `javax.faces.*` at the API level |
| *(example)* Startup message IDs | `CWWKZ0001I` | *(fill in after testing)* | |

Keeping this table up to date is the primary output of this compatibility
test.
