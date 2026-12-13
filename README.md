# Dan's Plugins Community Minecraft Server

## Description

DPC MC Server is an infrastructure-as-code Minecraft server for the Dan's Plugins Community. It uses Docker to provide a reproducible, configurable Spigot server pre-loaded with a curated set of DPC plugins.

## Installation

### First Time Installation

1. Install [Docker](https://docs.docker.com/get-docker/).
2. Install [Docker Compose](https://docs.docker.com/compose/install/) v2, which provides the `docker compose` command that `up.sh` and `down.sh` call. The standalone v1 `docker-compose` binary is not enough.
3. Install [Git](https://git-scm.com/downloads).
4. Clone this repository: `git clone https://github.com/Dans-Plugins/dpc-mc-server.git`
5. Copy `sample.env` to `.env` and configure as needed (see [Configuration Guide](CONFIG.md)).
6. Start the server: `./up.sh`

The first run compiles Spigot from source and takes several minutes. Starting the server also accepts the [Minecraft EULA](https://aka.ms/MinecraftEULA) on your behalf. See [First Steps](USER_GUIDE.md#first-steps) in the User Guide for both.

### Included Plugins

The server ships with the following DPC plugins (each can be toggled on or off via `.env`):

- [ActivityTracker](https://github.com/Dans-Plugins/ActivityTracker)
- [AlternateAccountFinder](https://github.com/Dans-Plugins/AlternateAccountFinder)
- [Currencies](https://github.com/Dans-Plugins/Currencies)
- [Dans-Essentials](https://github.com/Dans-Plugins/Dans-Essentials)
- [Dans-Set-Home](https://github.com/Dans-Plugins/Dans-Set-Home)
- [Dans-Spawn-System](https://github.com/Dans-Plugins/Dans-Spawn-System)
- [Fiefs](https://github.com/Dans-Plugins/Fiefs)
- [FoodSpoilage](https://github.com/Dans-Plugins/FoodSpoilage)
- [Mailboxes](https://github.com/Dans-Plugins/Mailboxes)
- [Medieval-Economy](https://github.com/Dans-Plugins/Medieval-Economy)
- [Medieval-Factions](https://github.com/Dans-Plugins/Medieval-Factions)
- [Medieval-Roleplay-Engine](https://github.com/Dans-Plugins/Medieval-Roleplay-Engine)
- [More-Recipes](https://github.com/Dans-Plugins/More-Recipes)
- [NetherAccessController](https://github.com/Dans-Plugins/NetherAccessController)
- [NoMoreCreepers](https://github.com/Dans-Plugins/NoMoreCreepers)
- [PlayerLore](https://github.com/Dans-Plugins/PlayerLore)
- [SimpleSkills](https://github.com/Dans-Plugins/SimpleSkills)
- [WildPets](https://github.com/Dans-Plugins/WildPets)

Third-party plugins are bundled alongside them and are toggled the same way: [BlueMap](https://bluemap.bluecolored.de/), [Dynmap](https://www.spigotmc.org/resources/dynmap.274/), [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/), [ViaBackwards](https://www.spigotmc.org/resources/viabackwards.27448/), and [ViaVersion](https://www.spigotmc.org/resources/viaversion.19254/).

Not every bundled plugin is enabled by default. See the [Configuration Guide](CONFIG.md) for each toggle's default value, and note that a toggle changed after the container already exists only takes effect once the container has been recreated with `./up.sh`.

## Usage

### Documentation

- [User Guide](USER_GUIDE.md) – Getting started and common scenarios
- [Commands Reference](COMMANDS.md) – Docker and server management commands
- [Configuration Guide](CONFIG.md) – All environment variable options

## Support

You can find the support Discord server [here](https://discord.gg/xXtuAQ2).

### Experiencing a bug?

Please fill out a bug report [here](https://github.com/Dans-Plugins/dpc-mc-server/issues/new).

- [Known Bugs](https://github.com/Dans-Plugins/dpc-mc-server/issues?q=is%3Aissue+is%3Aopen+label%3Abug)

## Contributing

- [CONTRIBUTING.md](CONTRIBUTING.md)

## Testing

The test scripts below run without Docker or network access, and the `test` job of the `Build` workflow runs all of them on every push to and pull request against `main`.

### Validating the Entrypoint Script

```
./tests/test-post-create.sh
```

The script exercises the plugin-toggle handling in `resources/post-create.sh` against a throwaway directory tree, checks that every `*_ENABLED` toggle in `sample.env` is handed to `manage_plugin_dependencies` by a top-level call rather than one nested inside a conditional (which would leave its `false` and invalid-value branches unreachable) and that every toggle so handed has a default in `sample.env`, and checks with a stub `java` that `start_server` replaces the script's shell with the server process, without building an image or starting a server. It prints `POST-CREATE TESTS: PASS` and exits `0` when every assertion holds.

### Validating the Convenience Scripts

```
./tests/test-scripts.sh
```

The script checks that `up.sh` and `down.sh` are tracked as executable, start with a bash shebang, call the Compose v2 `docker compose` plugin rather than the end-of-life `docker-compose` binary, and pass `bash -n`. It prints `SCRIPT TESTS: PASS` and exits `0` when every assertion holds. Nothing is run under Docker.

### Validating the Configuration Wiring

```
./tests/test-wiring.sh
```

The script checks that the configuration files agree with each other: every variable interpolated in `compose.yml` has a default in `sample.env` and every variable in `sample.env` is forwarded by `compose.yml`; every `*_ENABLED` toggle in `sample.env` is handed to `manage_plugin_dependencies` and every variable handed to it is defined in `sample.env`; every plugin prefix passed to `manage_plugin_dependencies` matches exactly one JAR in `resources/jars/` (case-sensitively); `MINECRAFT_VERSION` equals the `--rev` argument in the `Dockerfile`; the `Dockerfile` `ENTRYPOINT` uses the exec form; every variable in `sample.env` is documented in `CONFIG.md` with the default that `sample.env` sets, and in the order `sample.env` assigns them; the plugin lists in `README.md` and `COMMANDS.md` contain exactly the plugins, with the same links, as the `CONFIG.md` toggle tables; the `CONFIG.md` Plugin Dependencies table lists exactly the required dependencies (`depend:` in `plugin.yml`, read from each JAR with `unzip`) that bundled plugins declare on other bundled plugins; its Optional Integrations table lists exactly the optional dependencies (`softdepend:`) that bundled plugins declare on other bundled plugins; every plugin named in a `depend:` entry is itself bundled; the `sample.env` defaults never enable a plugin while disabling one it requires; the ports listed under Prerequisites in `USER_GUIDE.md` are exactly the host ports `compose.yml` publishes; each row of the "Viewing the Web Maps" table in `USER_GUIDE.md` gives the default that `sample.env` sets for its toggle and an address on a host port that `compose.yml` publishes; every `docker logs` and `docker exec` command in the documentation names the `container_name` that `compose.yml` sets; every file `resources/post-create.sh` rewrites on each start is named in the "Modifying Server Files" section of `USER_GUIDE.md`; every `plugins/<directory>/` that `resources/post-create.sh` edits is spelled exactly, case included, as a bundled JAR's `plugin.yml` `name:`, which is the directory Spigot creates; every setting that `resources/post-create.sh` rewrites with `sed` in a plugin's configuration file appears in the default copy of that file inside the bundled JAR, since `sed` silently changes nothing when its pattern does not match; `SERVER_DIR` in `resources/post-create.sh` is both the `compose.yml` target of the `dpcmcserver` volume and the `Dockerfile`'s final `WORKDIR`; `BUILD_DIR` is the `WORKDIR` BuildTools runs in; `RESOURCES_DIR` is the `jars` directory under the path the `Dockerfile` copies `resources/` to; the commands in `CONFIG.md` and `USER_GUIDE.md` that name paths inside the container use those directories, the `compose.yml` deposit-box mount, and the `compose.yml` service name; every script under `tests/` is run by the `test` job of `.github/workflows/build.yml` and appears as a command in the Testing sections of this file and `CONTRIBUTING.md`; and every entrypoint log line that the documentation quotes, recognised by its `[POST-CREATE]` prefix, is one that `resources/post-create.sh` passes to its `log` helper. It prints `WIRING TESTS: PASS` and exits `0` when every assertion holds. Nothing is run under Docker.

### Validating the Docker Build

```
docker build -t dpc-mc-server-test .
```

A successful build exits `0`. Near the end of its output it prints a `naming to docker.io/library/dpc-mc-server-test` step under BuildKit, the default builder in current Docker releases, or a `Successfully built` message under the legacy builder. Note that the build only proves the image compiles; `resources/post-create.sh` is the image's entrypoint and is never executed during a build.

## Development

### Test Server with Docker

A Docker Compose setup is available for local development and testing.

#### Setup

1. Copy `sample.env` to `.env` and configure as needed.
2. Start the test server: `./up.sh`

The server will be accessible at `localhost:25565`.

#### Modifying Server Files

1. While the server is running, run `docker exec -it dpc-mc-server /bin/bash`.
2. You will now be in the server's filesystem. Modify files as needed.
3. When you are done, run `exit` to exit the container.
4. Run `docker compose restart` to restart the server with your changes.

The entrypoint script runs again on every restart and rewrites some files, including `ops.json`, `eula.txt`, and the bundled plugin JARs, so edits to those do not survive. See [Modifying Server Files](USER_GUIDE.md#modifying-server-files) in the User Guide for the full list.

#### Stopping the Test Server

```
./down.sh
```

## Authors and Acknowledgement

### Developers

| Name | Main Contributions |
|------|--------------------|
| [DanTheTechMan](https://github.com/dmccoystephenson) | Creator and maintainer |

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE) (GPL-3.0).

You are free to use, modify, and distribute this software, provided that:

- Source code is made available under the same license when distributed.
- Changes are documented and attributed.
- No additional restrictions are applied.

See the [LICENSE](LICENSE) file for the full text of the GPL-3.0 license.

## Project Status

This project is in active development.
