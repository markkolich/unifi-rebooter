# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Project Overview

unifi-rebooter SSHes into UniFi access points and other Ubiquiti devices and reboots each one on
its own Quartz cron schedule. A small status page lists the configured devices. Built for Java 25,
it deploys as a single fat JAR.

## Build & Run Commands

```bash
# Full build: compile, tests, Checkstyle, PMD; the JAR goes to dist/unifi-rebooter-0.1-runnable.jar
mvn clean package

# Run locally against a config file of your own (never commit one: it holds SSH passwords)
java -Dconfig.file=/path/to/unifi-rebooter.conf -jar dist/unifi-rebooter-0.1-runnable.jar

# Tests only
mvn test
```

The server binds `--host` (default `127.0.0.1`) and `--port` (default `8080`), both picocli
options in `Application`. The status page is at `/unifi-rebooter/`.

## Architecture

- **Curacao** web framework (`@Component`, `@Controller`, `@Injectable` constructor injection),
  served by `curacao-jetty12-server`; `boot-package` is `com.kolich.unifi.rebooter`.
- **Typesafe/Lightbend Config** (HOCON): `components/config/UnifiRebooterTypesafeConfig` loads the
  `unifi-rebooter` block. `application.conf` holds only the defaults that carry no secrets.
- **Quartz**: `DeviceRebooterSchedulerFactory` builds the scheduler from `DeviceRebooterQuartzConfig`
  (`unifi-rebooter.quartz.thread-pool.size` and `.use-daemons`). These have no default in
  `application.conf`, so the external config file must set them.
- **Devices**: `DeviceRebooterConfig` reads `unifi-rebooter.devices`, a list of objects with
  `hostname`, `username`, `password` and `cronExpression` (a Quartz cron expression), all required.
  A blank one fails startup with `UnifiRebooterException`. Each `Device` gets a random UUID id.
- **Startup check**: `DeviceRebooterScheduler`'s constructor runs `uptime` over SSH on every device
  before scheduling it. If any device can't be reached, startup fails and the app answers 503. That
  is intended: the 503 is the health signal, so don't make the check lenient or skip it.
- **Reboots**: one `DeviceRebooterJob` and one cron trigger per device; the job runs `reboot`
  through `DeviceCommandExecutor` and logs a failure rather than throwing. `destroy()` clears
  pending jobs and shuts the scheduler down.
- **SSH**: `DeviceCommandExecutor` uses JSch with password auth and `StrictHostKeyChecking=no`, and
  logs each command's trimmed stdout.
- **Status page**: `controllers/Index` renders `templates/index.ftl` (FreeMarker, through
  `UnifiRebooterFreeMarkerContent`) with each device's hostname, username and cron expression, and
  the build number and timestamp. Never add the password to it.
- **Build version**: `BuildVersion` reads `unifi-rebooter/version/build.properties`, which Maven
  resource filtering fills in from `buildnumber-maven-plugin` (git hash, timestamp, branch). The git
  hash is stamped at build time, so commit before building anything you deploy.

## Security

- Device passwords live only in the external config file, never in `application.conf`, tests,
  commits or logs. Don't print the config file.
- Use placeholder hostnames (`my.device-1.local`) and `foobar`-style values in tests, docs and
  commit messages, never real device names or addresses.

## Code Style

Checkstyle and PMD (rules from kolich-build-config via kolich-parent) run in `mvn package`, and
compiler warnings are errors. Notably: `final` params/locals, member fields end in `_`,
non-exception classes are `final`, method/record parameters start on a new line, wrapped lines
indent exactly 8 more than the statement (never deeper: extract a local instead), fields before
nested types, `/* package */` on package-private members, Javadoc summary sentences end with a
period, overloads next to each other, and the MIT license header is on every `.java` file.
Collections: Guava `Immutable*` wherever possible, `Lists.newArrayList()` / `Maps.newHashMap()` /
`Sets.newHashSet()` otherwise. The style these rules enforce, and the parts no rule can check, are
written down in `CODESTYLE.md` at the root of kolich-parent: read it before writing new code.
Since kolich-parent 1.4.0 the rules also require: fields assigned in a constructor rather than
where they are declared, public methods before private ones, a utility class with a private
constructor, try blocks nested at most one deep, a method that can return null annotated
`@Nullable`, Javadoc in prose without `@param` or `@return` tags, streams collected with Guava's
immutable collectors (never `Collectors.toList()` or `Stream.toList()`), test method names that
end in `Test`, and files of at most 500 lines.

## Testing

- JUnit + Mockito; tests in `src/test/java/`, logging from `src/test/resources/logback-test.xml`.
- There is little to test without real devices: the suite covers the FreeMarker content builder.
  Don't add tests that SSH anywhere, and don't assert on log output.
