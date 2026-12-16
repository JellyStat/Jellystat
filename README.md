# Jellystat

**Jellystat** is a free and open source statistics app for Jellyfin and Emby. It tracks live sessions, watch history, users and libraries, and turns them into statistics and reports.

> [!IMPORTANT]
> **This is the new home of Jellystat.** Jellystat v2 is a ground-up rewrite, and all development, releases, issues and discussions now happen here.
>
> The original Jellystat (v1) lives at **[CyferShepard/Jellystat](https://github.com/CyferShepard/Jellystat)**. It is no longer developed, but you can bring your watch history over. See [Migrating from v1](#migrating-from-v1).

## Features

### Whats New

- **Multiple servers:** track several Jellyfin and Emby servers from one Jellystat instance.
- **Sign in with Jellyfin/Emby Accounts:** Your users can now sign in and view their statistics.
- **More Stats:** Your users can now sign in and view their statistics.
- **Custom Reports:** build custom reports, export them as PDF, PNG, or schedule them to be sent out via webhooks.
- **Webhooks:** get notified when playback starts or ends, new media is added, or a full sync finishes, plus more.
- **History import and migration:** import watch history from a v1 backup or the Playback Reporting plugin, and relink unlinked activity to library items.

- **All new API:** With improved speed, system resource usage and enhanced functionality, all with a new coat of paint. The new API allows for more freedom to query statistics data, with the help of [Gridify](https://alirezanet.github.io/Gridify/) for filtering and pagination

- **All new API:** The new UI gives a better cleaner look, with improved user experience in mind. Special thanks to [SlayerTO](https://github.com/SlayerTO) for helping lay the ground work for the new design.

### And just like before

- **Live sessions:** see what's playing right now, updated in real time over WebSockets.
- **Activity:** full watch history across every user and library.
- **Users, libraries and items:** per-user, per-library and per-item overviews and statistics.
- **Statistics:** charts and breakdowns of what's watched, when and by whom.
- **Backups:** scheduled and on-demand backups of your Jellystat data.
- **Geolocation:** optional IP geolocation through MaxMind GeoLite.
- **Translations:** the UI is translatable. See [Translating](#translating).

## Installation

Jellystat is supported on these platforms. Both need a PostgreSQL database.

| Platform            | How it's installed                                    | Where to get it                                                                                                                |
| ------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| [Docker](#docker)   | Container image, set up with Docker Compose           | `ghcr.io/jellystat/jellystat-api-core` or `cyfershepard/jellystat-api-core` (see [Images](#images))                            |
| [Windows](#windows) | Installer that sets Jellystat up as a Windows service | `Jellystat-Setup-x.x.x.x.exe` from the [JellyStat-API-Core releases](https://github.com/JellyStat/JellyStat-API-Core/releases) |

### Docker

Jellystat runs as a single Docker container next to a PostgreSQL database.

1. Download [`docker-compose.yml`](docker-compose.yml) and [`.env.example`](.env.example) into an empty folder.
2. Copy `.env.example` to `.env` and set at least `DB_PASSWORD` and `JWT_KEY`.
3. Start it:

   ```bash
   docker compose up -d
   ```

4. Open `http://<your-server>:3000` and follow the setup wizard to connect your Jellyfin or Emby server.

Every setting is listed in [Environment Variables](#environment-variables) below.

#### Images

The same image is published to both registries, for `linux/amd64` and `linux/arm64`. Use whichever you prefer in `docker-compose.yml`:

| Registry                  | Image                                                                                                                       |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| GitHub Container Registry | [`ghcr.io/jellystat/jellystat-api-core`](https://github.com/JellyStat/JellyStat-API-Core/pkgs/container/jellystat-api-core) |
| Docker Hub                | [`cyfershepard/jellystat-api-core`](https://hub.docker.com/r/cyfershepard/jellystat-api-core)                               |

| Tag         | What it is                                                   |
| ----------- | ------------------------------------------------------------ |
| `latest`    | The latest build from `main` (recommended)                   |
| `<version>` | A specific version, for example `2.0.0.0`, to pin an install |

### Windows

Jellystat runs natively on Windows as a service. The installer, `Jellystat-Setup-x.x.x.x.exe`, is attached to each [JellyStat-API-Core release](https://github.com/JellyStat/JellyStat-API-Core/releases).

1. Install [PostgreSQL](https://www.postgresql.org/download/windows/) if you don't already have a server you can use.
2. Download `Jellystat-Setup-x.x.x.x.exe` from the [latest release](https://github.com/JellyStat/JellyStat-API-Core/releases/latest) and run it.
3. Enter your PostgreSQL details and the web port when the installer asks. The installer also generates a `JWT_KEY`, and saves everything to `jellystat.json` in the install folder (`C:\Program Files\Jellystat` by default).
4. Jellystat is installed as a Windows service and starts automatically. Open `http://<your-server>:<port>` and follow the setup wizard.

Upgrading with a newer installer keeps your existing `jellystat.json`. Uninstalling removes the service but leaves `jellystat.json` and the `backups` folder behind.

#### Settings on Windows

Any [environment variable](#environment-variables) can be set in `jellystat.json`, using the variable name as the key. A fresh install writes a file like this:

```json
{
  "DB_HOST": "localhost",
  "DB_PORT": "5432",
  "DB_NAME": "jellystat",
  "DB_USERNAME": "postgres",
  "DB_PASSWORD": "my-db-password",
  "JWT_KEY": "generated-by-the-installer",
  "Urls": "http://*:3000"
}
```

`Urls` sets the port Jellystat listens on. You can also set any of these as system environment variables, and those take priority over `jellystat.json`. Restart the **Jellystat** service after changing either.

The file contains your database password and JWT key, so only Administrators, SYSTEM and the Jellystat service account can read it. Edit it from an elevated editor.

## Migrating from v1

> [!WARNING]
> **Only your watch history (playback activity) moves from v1 to v2.** Users, libraries and items are synced fresh from your media server. Jellystat accounts, settings and API keys are not carried over, so you set those up again.
>
> Jellystat v2 uses a new database. Don't point it at your v1 database: install it alongside v1 and import a v1 backup, as below. Your v1 install isn't changed, so you can keep it until you're happy with v2.

1. **Back up v1.** In your v1 Jellystat, go to **Settings → Backup**, create a new backup and download the file (`.jsonl`, or `.json` from older versions).
2. **Install Jellystat v2** with the [Installation](#installation) steps for your platform. Use a new database, not the v1 one.
3. **Connect the same media server.** Run the setup wizard and add the same Jellyfin or Emby server that v1 was tracking. Imported history is matched by server ID, so it has to be the same server, not a copy.
4. **Restore the backup.** In Jellystat v2, go to **Settings → Backups**, click **Upload** and pick the v1 file. Then click **Restore** on it and type `restore` to confirm.
5. **Check the result.** The restore shows up in the task logs with the number of rows imported. Run a **full sync** if your libraries and users aren't there yet, so the imported history links up to them.

History entries from v1 that have no server ID, or belong to a server you haven't added to Jellystat v2, are skipped. If several servers were tracked in v1, add all of them before restoring.

## Environment Variables

With Docker, set these in your `.env` file. On Windows, set them in `jellystat.json` or as system environment variables. See [Settings on Windows](#settings-on-windows).

| Env                                  | Default     | Example                         | Description                                                                                                                                                                                  |
| ------------------------------------ | ----------- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DB_HOST `REQUIRED`                   | `null`      | `jellystat-db` or `192.168.0.5` | Hostname/IP of the PostgreSQL server. The compose file sets this to `jellystat-db`                                                                                                           |
| DB_PORT                              | `5432`      | `5432`                          | Port PostgreSQL is running on                                                                                                                                                                |
| DB_NAME                              | `jellystat` | `jellystat`                     | Name of the PostgreSQL database                                                                                                                                                              |
| DB_USERNAME `REQUIRED`               | `null`      | `jellystat`                     | Username used to connect to the database                                                                                                                                                     |
| DB_PASSWORD `REQUIRED`               | `null`      | `my-db-password`                | Password used to connect to the database                                                                                                                                                     |
| JWT_KEY                              | random      | `openssl rand -base64 48`       | Key used to sign sign-in tokens. Must be at least 32 characters. If it isn't set, a new random key is generated on every start and everyone has to sign in again after a restart             |
| TZ                                   | `Etc/UTC`   | `Europe/Paris`                  | Server timezone (see the [tz database list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List)). Docker only: on Windows, Jellystat uses the system timezone                 |
| UI_URI                               | `null`      | `https://ui.example.com`        | Origin allowed to call the API from a browser (CORS). Only needed if you host the UI separately from the API                                                                                 |
| ALLOW_UNAUTHENTICATED_PASSWORD_RESET | `false`     | `true`                          | Recovery mode for a locked-out admin. While it's on, **anyone who can reach Jellystat can reset local user passwords**. Turn it on, recover access, then turn it off and restart             |
| MINIMUM_SECONDS_TO_INCLUDE_PLAYBACK  | `1`         | `10`                            | The minimum time (in seconds) to include a playback record, which can be used to exclude short playbacks                                                                                     |
| NEW_WATCH_EVENT_THRESHOLD_HOURS      | `1`         | `1-12`                          | The max time between watch sessions before a new session is created. A watch of the same item within this many hours is added onto the last session; after it, a new watch event is recorded |
| REJECT_SELF_SIGNED_CERTIFICATES      | `true`      | `false`                         | Set to `false` to connect to a Jellyfin or Emby server that uses a self-signed certificate. Certificate errors from the media server are then ignored                                        |
| COMPLETION_THRESHOLD_PERCENTAGE      | `90`        | `95`                            | Percentage of an item that must be played for it to count as completed                                                                                                                       |
| JS_GEOLITE_ACCOUNT_ID                | `null`      | `123456`                        | [maxmind.com](https://www.maxmind.com/en/accounts/current/edit) account ID used for geolocating IP addresses                                                                                 |
| JS_GEOLITE_LICENSE_KEY               | `null`      | `ASDWdaSdawe2sd186`             | License key you generate on MaxMind to use their geolocation service                                                                                                                         |
| REPORTS_MAX_ROWS                     | `10000`     | `50000`                         | Maximum number of rows a single report can return                                                                                                                                            |

With Docker, the container listens on port `8080`. Mount a volume at `/app/backups` so backup files survive container updates.

## Getting help

- **Bugs and feature requests:** [open an issue](https://github.com/JellyStat/Jellystat/issues/new/choose) here. Please report all problems in this repo, even if you think they're in the UI or API. We'll move them if needed.
- **Questions and ideas:** use [Discussions](https://github.com/JellyStat/Jellystat/discussions).
- **Chat:** join us on [Discord](https://discord.gg/9SMBj2RyEe).
- **Security issues:** don't open a public issue. See the [security policy](https://github.com/JellyStat/.github/blob/main/SECURITY.md).

## Project structure

Jellystat v2 is split across a few repositories in the [JellyStat organisation](https://github.com/JellyStat):

| Repository                                                            | What it is                                                                                |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **[Jellystat](https://github.com/JellyStat/Jellystat)** (this repo)   | Start here: install docs, Docker Compose, issues and discussions                          |
| [JellyStat-API-Core](https://github.com/JellyStat/JellyStat-API-Core) | The backend: .NET API, database and background tasks. Its Docker image also serves the UI |
| [Jellystat-UI](https://github.com/JellyStat/Jellystat-UI)             | The web interface: Next.js and Tailwind CSS                                               |

## Contributing

Code contributions go to the repository for the part you're changing. Read the [contributing guide](https://github.com/JellyStat/.github/blob/main/CONTRIBUTING.md) first.

### Translating

Translations live in the UI repo. See [TRANSLATING.md](https://github.com/JellyStat/Jellystat-UI/blob/main/TRANSLATING.md) to add or improve a language.

## Licence

Jellystat is licensed under the [GNU General Public License v3.0](LICENSE).
