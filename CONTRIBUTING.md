# Contributing

## Thank You

Thank you for your interest in contributing to DPC MC Server! This guide will help you get started.

## Links

- [Website](https://dansplugins.com)
- [Discord](https://discord.gg/xXtuAQ2)

## Requirements

- A GitHub account
- Git installed on your local machine
- [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/) v2 (the `docker compose` command, which `up.sh` and `down.sh` call) installed locally
- `unzip` installed locally, which `tests/test-wiring.sh` uses to read each bundled JAR's `plugin.yml`
- A basic understanding of Docker and shell scripting

## Getting Started

1. [Sign up for GitHub](https://github.com/signup) if you don't have an account.
2. Fork the repository by clicking **Fork** at the top right of the repo page.
3. Clone your fork: `git clone https://github.com/<your-username>/dpc-mc-server.git`
4. Copy `sample.env` to `.env` and configure as needed.
5. Start the server: `./up.sh`
   If you encounter errors, please open an issue.

## Identifying What to Work On

### Issues

Work items are tracked as [GitHub issues](https://github.com/Dans-Plugins/dpc-mc-server/issues).

### Milestones

Issues are grouped into [milestones](https://github.com/Dans-Plugins/dpc-mc-server/milestones) representing upcoming releases.

## Making Changes

1. Make sure an issue exists for the work. If not, create one.
2. Switch to `main` and update it: `git checkout main && git pull`
3. Create a branch: `git checkout -b <branch-name>`
4. Make your changes.
5. Test your changes (see [Testing](#testing)).
6. Commit: `git commit -m "Description of changes"`
7. Push: `git push origin <branch-name>`
8. Open a pull request against `main`, link the related issue with `#<number>`.
9. Address review feedback.

## Testing

Run the entrypoint tests, which check the plugin-toggle handling in `resources/post-create.sh` against a throwaway directory tree, that every `*_ENABLED` toggle in `sample.env` reaches `manage_plugin_dependencies` through a top-level call and every toggle passed to it has a default in `sample.env`, and that `start_server` replaces the script's shell with `java`:

```
./tests/test-post-create.sh
```

A passing run ends with `POST-CREATE TESTS: PASS` and exits `0`.

Run the convenience-script tests, which check that `up.sh` and `down.sh` are executable, declare a bash shebang, call the Compose v2 `docker compose` plugin, and pass `bash -n`:

```
./tests/test-scripts.sh
```

A passing run ends with `SCRIPT TESTS: PASS` and exits `0`.

Run the wiring tests, which check that:

- `sample.env`, `compose.yml`, `resources/post-create.sh`, `resources/jars/`, the `Dockerfile` `--rev` argument, and `CONFIG.md` agree with each other;
- `CONFIG.md` documents the `sample.env` variables in the order `sample.env` assigns them;
- the `Dockerfile` `ENTRYPOINT` uses the exec form;
- the plugin lists in `README.md` and `COMMANDS.md` match the `CONFIG.md` toggle tables;
- the `CONFIG.md` Plugin Dependencies table matches the `depend:` entries in the bundled JARs' `plugin.yml` files (read with `unzip`), and its Optional Integrations table matches their `softdepend:` entries on other bundled plugins;
- every plugin named in a `depend:` entry is itself bundled, and the `sample.env` defaults never enable a plugin while disabling one it requires;
- the ports and container name set in `compose.yml` match those given in the documentation;
- each row of the "Viewing the Web Maps" table in `USER_GUIDE.md` gives the toggle default that `sample.env` sets and a host port that `compose.yml` publishes;
- every file `resources/post-create.sh` rewrites on each start is named in the "Modifying Server Files" section of `USER_GUIDE.md`;
- every `plugins/<directory>/` that `resources/post-create.sh` edits is spelled exactly, case included, as a bundled JAR's `plugin.yml` `name:`;
- every setting that `resources/post-create.sh` rewrites with `sed` in a plugin's configuration file appears in the default copy of that file inside the bundled JAR (read with `unzip`);
- the `SERVER_DIR`, `BUILD_DIR`, and `RESOURCES_DIR` paths in `resources/post-create.sh` match the `Dockerfile` `WORKDIR` and `COPY` lines and the `compose.yml` volume target;
- the commands in `CONFIG.md` and `USER_GUIDE.md` that name paths inside the container use those directories, the `compose.yml` deposit-box mount, and the `compose.yml` service name;
- every script under `tests/` is run by the `test` job of `.github/workflows/build.yml` and appears as a command in the Testing sections of `README.md` and this file;
- every entrypoint log line that the documentation quotes, recognised by its `[POST-CREATE]` prefix, is one that `resources/post-create.sh` passes to its `log` helper.

Run them after adding, renaming, or removing a plugin toggle or configuration variable, after changing a toggle's default, after replacing a JAR, after changing the Minecraft version, after changing a published port, the container name, or a path inside the container, after adding or removing a file the entrypoint rewrites, after rewording a message the entrypoint logs, and after adding a test script:

```
./tests/test-wiring.sh
```

A passing run ends with `WIRING TESTS: PASS` and exits `0`.

The `test` job of the `Build` workflow runs all of these scripts on every pull request, so a failure in any of them fails the pull request's checks. Running them locally first gives the same result in under a second.

Validate the Docker image builds successfully:

```
docker build -t dpc-mc-server-test .
```

The build compiles Spigot from source and does not run `resources/post-create.sh`, so a green build says nothing about the entrypoint's runtime behaviour. Changes to that script need the entrypoint tests above and a manual `./up.sh` run.

For manual end-to-end testing, start a local server:

```
./up.sh
```

Stop it when done:

```
./down.sh
```

## Questions

Ask in the [Discord server](https://discord.gg/xXtuAQ2).
