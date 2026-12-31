# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.9.15] - 2026-12-31

### Fixed

- **The pre-restore snapshot is written to the backups volume, not to `/tmp`.** `/tmp` in the backups container is a tmpfs, so the snapshot counted against that container's memory limit (256 MB by default). Restoring over a database whose compressed dump did not fit would stop at the snapshot, before anything was changed, and a snapshot that did fit was lost when the container restarted, although the script calls it your rollback. It is now `pre-restore-<timestamp>.sql.gz` next to the backups: it needs free space for one more dump, pruning never deletes it, and a failed snapshot leaves no partial file. Found by reading the script; the end-to-end test now checks that the snapshot is on disk, is a valid archive and holds the state from before the restore.

## [1.9.14] - 2026-12-23

### Security

- **`quay.io/keycloak/keycloak:26.8.4` was rebuilt upstream**; the pin moved from `sha256:2fb894a2f22d…` to `sha256:d6fa62cdbf02…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.13] - 2026-12-22

### Security

- **`quay.io/keycloak/keycloak:26.8.4` was rebuilt upstream**; the pin moved from `sha256:787cf57bff6f…` to `sha256:2fb894a2f22d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.12] - 2026-12-22

### Changed

- **`quay.io/keycloak/keycloak:26.8.3` moved to `quay.io/keycloak/keycloak:26.8.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.11] - 2026-12-19

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:dd87c419ad69…` to `sha256:ecbbbb045309…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.10] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.9] - 2026-12-16

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:07abc3f43c93…` to `sha256:dd87c419ad69…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.8] - 2026-12-16

### Changed

- **`quay.io/keycloak/keycloak:26.8.2` moved to `quay.io/keycloak/keycloak:26.8.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.7] - 2026-12-15

### Security

- **`quay.io/keycloak/keycloak:26.8.2` was rebuilt upstream**; the pin moved from `sha256:b12c63c23040…` to `sha256:8671e6d0c04b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.6] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.5] - 2026-12-08

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`quay.io/keycloak/keycloak:26.8.2` was rebuilt upstream**; the pin moved from `sha256:7e66a96e4739…` to `sha256:b12c63c23040…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.4] - 2026-12-06

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.9.3] - 2026-11-25

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:3950ad7c3148…` to `sha256:07abc3f43c93…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.2] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.1] - 2026-11-22

### Fixed

- **`KEYCLOAK_ADMIN_HOSTNAME`, `KEYCLOAK_PUBLIC_REALMS` and `KEYCLOAK_ADMIN_ALLOWED_IPS` are declared in `.env.example`, empty.** v1.9.0 listed them only as commented examples, and fleet conformance reads a `${VAR:+...}` with no default as a variable the file you copy must declare. Empty already meant what these variables meant before they existed, so nothing changes for a deployment: the compose file renders the same with and without the three lines. The comment above each one says what empty means and gives an example value.

## [1.9.0] - 2026-11-22

### Added

- **Optional admin isolation, as Keycloak's reverse-proxy guide recommends:**
  `KEYCLOAK_ADMIN_HOSTNAME`, `KEYCLOAK_PUBLIC_REALMS` and
  `KEYCLOAK_ADMIN_ALLOWED_IPS`. The first gives the Admin Console, the Admin
  REST API and the `master` realm a hostname of their own (Keycloak's
  `hostname-admin`), the second names the realms the public hostname serves,
  with `/resources/` and RFC 8414 discovery, and the third allows only the
  listed source addresses on everything else. Left unset, every path reaches
  Keycloak on `KEYCLOAK_HOSTNAME` from every source, through the same `keycloak`
  router as before: the new `keycloak-public` router ranks below it until a
  public realm or an allowlist is set, so a middleware an override attaches to
  `keycloak` still covers every path.
- **A separate admin hostname needs the `master` realm's frontend URL set to
  it.** Keycloak builds the `master` sign-in form from `KEYCLOAK_HOSTNAME`, so
  without it the Admin Console's sign-in on the admin hostname posts to the
  public one and fails ("Restart login cookie not found", or 404 once `master`
  is not public). Measured on 26.8.2; the README gives the two `kcadm.sh`
  commands and how to go back.
- **`tests/routing.sh`, run by CI in three setups.** With nothing set, in the
  deploy job: the Admin Console, discovery and the console's own sign-in on the
  one hostname. With a separate admin hostname, realm `company` public and an
  allowlist, then on one hostname with the allowlist, in the new
  `split-routing` job: what the public side serves and refuses (`master`, other
  realms, `company-test`, `/admin/`), 403 from outside the allowlist, and the
  Admin Console sign-in from inside it, proven to fail until the frontend URL
  is set.

### Fixed

- **The README's success check asked the public URL for `/health/ready` and
  expected 200.** Keycloak serves health on its management port 9000, which
  Traefik never reaches, so the public URL answers 404. It now asks for `master`
  discovery.

## [1.8.26] - 2026-11-20

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:63e83b5a3dc3…` to `sha256:3950ad7c3148…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`quay.io/keycloak/keycloak:26.8.2` was rebuilt upstream**; the pin moved from `sha256:c68e286cacd8…` to `sha256:7e66a96e4739…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.25] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.24] - 2026-11-13

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:f9a7b9ebf6f5…` to `sha256:63e83b5a3dc3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`quay.io/keycloak/keycloak:26.8.2` was rebuilt upstream**; the pin moved from `sha256:723b1d6e254c…` to `sha256:c68e286cacd8…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.23] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.8.22] - 2026-11-09

### Security

- **`quay.io/keycloak/keycloak:26.8.2` was rebuilt upstream**; the pin moved from `sha256:3879c6232484…` to `sha256:723b1d6e254c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.21] - 2026-11-07

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:933463a6c8eb…` to `sha256:f9a7b9ebf6f5…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.20] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:92627e6a99f7…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.19] - 2026-11-06

### Changed

- **`quay.io/keycloak/keycloak:26.8.1` moved to `quay.io/keycloak/keycloak:26.8.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:92627e6a99f7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.18] - 2026-11-06

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:5db6dac2ef5d…` to `sha256:933463a6c8eb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.17] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.16] - 2026-11-01

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:1beaa3084eee…` to `sha256:5db6dac2ef5d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.15] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`quay.io/keycloak/keycloak:26.8.1` was rebuilt upstream**; the pin moved from `sha256:a78d6b795721…` to `sha256:3f3c5f8e03c6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.14] - 2026-10-28

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:9e2cf6287f25…` to `sha256:1beaa3084eee…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.13] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.12] - 2026-10-23

### Security

- **`quay.io/keycloak/keycloak:26.8.1` was rebuilt upstream**; the pin moved from `sha256:79c623a22aba…` to `sha256:a78d6b795721…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.11] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.10] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:a902560563d3…` to `sha256:9e2cf6287f25…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.9] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:ca0bd484cb98…` to `sha256:a902560563d3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.8] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.7] - 2026-10-13

### Changed

- **`quay.io/keycloak/keycloak:26.8.0` moved to `quay.io/keycloak/keycloak:26.8.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [1.8.6] - 2026-10-10

### Security

- **`quay.io/keycloak/keycloak:26.8.0` was rebuilt upstream**; the pin moved from `sha256:b0f60d489d51…` to `sha256:27b3230fbabb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.5] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.4] - 2026-10-08

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:65b16a8b326e…` to `sha256:ca0bd484cb98…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.3] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.2] - 2026-10-06

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:1a6ab3f5345e…` to `sha256:65b16a8b326e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.8.1] - 2026-10-01

### Changed

- **`quay.io/keycloak/keycloak:26.7.4` moved to `quay.io/keycloak/keycloak:26.8.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.8.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  Asked for in [#45](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/issues/45).

## [1.7.8] - 2026-09-25

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:a3b7f434b2dc…` to `sha256:1a6ab3f5345e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.7] - 2026-09-23

### Fixed

- **A failed restore was reported as completed.** `psql` ran without
  `ON_ERROR_STOP`, so a dump that stopped loading half-way still ended in
  "Restore completed" and a healthy-looking Keycloak on a partial database; a
  failure in `dropdb` left Keycloak stopped. The restore now stops at the first
  failed statement, prints the rollback command for the pre-restore snapshot,
  and starts Keycloak again whatever happens.
- **CI never ran the restore script.** The end-to-end test restored with its
  own drop/create/load, so the script a person runs on their worst day was not
  the one that passed. The test now runs `keycloak-restore-database.sh` itself,
  answering its two prompts on stdin, and requires the marker written after the
  backup to be gone.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.7.6] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.5] - 2026-09-19

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:f1c3376c26f2…` to `sha256:a3b7f434b2dc…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.4] - 2026-09-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.3] - 2026-09-17

### Changed

- **`quay.io/keycloak/keycloak:26.7.3` moved to `quay.io/keycloak/keycloak:26.7.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.7.2] - 2026-09-14

### Security

- **`quay.io/keycloak/keycloak:26.7.3` was rebuilt upstream**; the pin moved from `sha256:ff4257d0d64e…` to `sha256:29be7252db0a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.1] - 2026-09-07

### Changed

- **`update.sh` names any new required variable before it moves.** An update can add a required variable; `docker compose up` used to stop on it after the checkout, with the tree already on the new tag. The script now lists the variables that appeared in `.env.example` since your version and refuses, before anything has moved, when a required one is not in your `.env`. Names only, never values.

exactly what
  the restore script and the end-to-end test pick. Every backup is now written
  to `<name>.partial` and renamed only after the dump succeeds, so the real
  name never exists unless the file behind it is complete. Verified by killing
  a dump in flight: before, the restore path selected a file that failed
  `gzip -t`; after, it finds nothing to select.

## [1.6.0] - 2026-09-04

### Added

- **A shutdown grace period for PostgreSQL.** Docker stops a container with
  SIGTERM and ten seconds, then SIGKILL. That default is not always enough:
  PostgreSQL has a checkpoint to write, MariaDB has InnoDB to flush, and Redis
  saves its dataset on the way out. Killed halfway, the next start does crash
  recovery, and a Redis holding another application's file locks leaves them
  behind for a person to clear by hand. Sixty seconds now, overridable per
  service with `<PREFIX>_STOP_GRACE_PERIOD` in `.env`. The backup sidecar is
  deliberately left alone: its failure mode is a truncated dump file, which a
  longer grace period does not fix.

## [1.5.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected. Proposed in #40.

## [1.4.0] - 2026-09-02

### Added

- **`update.sh`: unattended updates to released states.** Fetches tags
  and moves the checkout to the newest release (the only states CI has
  fully built, booted, and smoke-tested), then redeploys. Refuses to
  cross a major template version without `--allow-major`, refuses to
  touch a checkout with local modifications, and supports `--dry-run`.
  Designed for cron/systemd timers; the README documents the reasoning
  and why this is a host-side script rather than a socket-mounted
  updater container. Grew out of the discussion in #40.

## [1.3.0] - 2026-09-01

### Added

- **Resource limits are now `.env`-overridable**: the same interpolation
  pattern as the image pins. All four services (Keycloak, PostgreSQL,
  Traefik, backups) read their `deploy.resources` values from
  `${<SERVICE>_MEMORY_LIMIT:-…}` / `${<SERVICE>_CPU_LIMIT:-…}` (and the
  matching `_RESERVATION` variables), with the previous hardcoded values
  as defaults. Nothing changes unless you set the variables; an override
  in `.env` now survives replacing the compose file on upgrade.
  Requested by @chattytak in issue #42. The full variable list with
  defaults is documented in `.env.example`.

## [1.2.0] - 2026-08-31

### Changed

- **Image pins moved into the compose file as interpolation defaults**
  (`x-images` block, `${VAR:-tag@sha256:…}`), so `git pull` alone delivers
  the version combination this repository has tested, no manual syncing of
  `*_IMAGE_TAG` lines into your `.env` after each release. `.env` now
  carries only secrets and deliberate overrides; setting `TRAEFIK_IMAGE_TAG`,
  `KEYCLOAK_POSTGRES_IMAGE_TAG`, or `KEYCLOAK_IMAGE_TAG` there still wins
  over the default, which also means existing deployments change nothing on
  upgrade until they remove those lines. Design suggested by @chattytak in
  the issue #40 follow-up. CI (Trivy matrix, `check-pin-freshness`, both
  ephemeral test `.env` generators) now reads pins from the `x-images`
  block; `.env.example` documents the override pattern with commented
  examples.

## [1.1.1] - 2026-08-31

### Security

- **Keycloak bumped 26.7.2 → 26.7.3**
  (`quay.io/keycloak/keycloak:26.7.3@sha256:ff4257d0…`). Upstream security
  release published 2026-08-31 addressing 20 CVEs, including an LDAP
  certificate hostname-verification bypass, an OIDC unsigned-JWT assertion
  policy bypass, and authorization bypasses in fine-grained admin
  permissions. Caught by the weekly `check-pin-freshness` job on its first
  scheduled run. The exact failure mode issue #40 reported can no longer
  sit unnoticed. Same upgrade path as v1.1.0: back up, `docker compose
  pull && up -d`; schema migrates forward automatically.

## [1.1.0] - 2026-08-30

Security release. Every deployment pinned to v1.0.0 runs Keycloak 26.2.5,
which is affected by CVE-2026-18963 (CVSS 9.1) and eight further High-severity
fixes shipped upstream since. Upgrade path for standard deployments:
`git pull && docker compose pull && docker compose up -d`: Keycloak migrates
its schema forward automatically on first start. Take a database backup first
(the `backups` sidecar gives you one at most `KEYCLOAK_BACKUP_INTERVAL` old);
Keycloak does not support schema rollback, so the way back from a failed
upgrade is `keycloak-restore-database.sh` with the previous image pin.

### Security

- **Keycloak bumped 26.2.5 → 26.7.2** (`quay.io/keycloak/keycloak:26.7.2@sha256:9d1f1b2b…`).
  Picks up every CRITICAL/HIGH fix published since 26.2.5, including
  CVE-2026-18963 (unauthenticated account takeover via password-reset flow
  bypass, CVSS 9.1, fixed in 26.7.2) and the 26.5.x/26.6.x authentication- and
  authorization-bypass series. Reported in issue #40. No compose-file changes
  required: `KC_BOOTSTRAP_ADMIN_*`, health endpoint on port 9000, and the
  Phase 7 hardening all behave identically on 26.7.2.
- **Traefik bumped 3.2 → 3.7** (`traefik:3.7@sha256:9c2a54d8…`). Traefik
  3.2's vendored Docker client cannot talk to Docker Engine 29: the docker
  provider fails with `Error response from daemon: ""` in a retry loop and
  no routers are ever created, so the stack silently serves 404s on hosts
  running current Docker. Verified locally: 3.2 fails against Docker Desktop
  29.6.1, 3.6+ works. All Traefik flags used by this template are unchanged
  across 3.2 → 3.7.
- **`postgres:16` digest refreshed** (`71e27bf6… → f1c3376c…`). Upstream had
  repushed the tag; the pinned digest was stale.

### Fixed

- **Image-pin tracking actually works now.** The previous release claimed
  Dependabot's `docker` ecosystem watched the image pins. It never did:
  Dependabot only parses Dockerfiles and compose files with literal `image:`
  values, while this repo pins images in `.env.example` behind compose
  variables. That gap is how the Keycloak pin sat on 26.2.5 through five
  upstream security releases (issue #40). Replaced with a weekly
  `check-pin-freshness` CI job that re-resolves each pinned tag against its
  registry (digest drift) and compares the pinned Keycloak version and
  Traefik minor line against the latest upstream GitHub releases. Any
  mismatch fails the run and notifies the maintainer. The dead `docker` ecosystem entry is removed from
  `dependabot.yml` with a comment explaining why.
- **Image pins now live in exactly one file.** The pins were previously
  duplicated in four places (`.env.example`, the Trivy scan matrix, and two
  CI ephemeral `.env` heredocs). A bump had to hit all four. The Trivy
  matrix and both CI `.env` generation steps now read the pins from
  `.env.example` at runtime.

## [1.0.0] - 2026-05-06

First semver release. Stable reference point for downstream production pinning. Brings the repo to full compliance with [`self-host-repo-hardening-runbook` v1.3.0+](https://github.com/heyvaldemar/self-host-repo-hardening-runbook), the canonical Compose-stack reference implementation across the augmented eight-phase standard.

### Changed (BREAKING for stacks with custom modifications)

- **Container hardening (Phase 7)** applied to every service per [self-host-repo-hardening-runbook → Phase 7](https://github.com/heyvaldemar/self-host-repo-hardening-runbook/blob/main/RUNBOOK.md#phase-7--container-security-context--resource-limits):
  - `security_opt: no-new-privileges:true` on all four services.
  - `cap_drop: [ALL]` on all four services with minimal `cap_add` per service:
    - `postgres`: `CHOWN`, `DAC_READ_SEARCH`, `FOWNER`, `SETGID`, `SETUID` (needed by `docker-entrypoint.sh` to chown the data dir on first boot and `gosu` to drop to the postgres user).
    - `traefik`: `NET_BIND_SERVICE` (needed to bind to ports 80/443 even as root once `cap_drop` strips it).
    - `keycloak`, `backups`: no `cap_add`: neither service needs any Linux capability for normal operation.
  - `read_only: true` with explicit `tmpfs` mounts on `postgres` (`/tmp` + `/var/run/postgresql`), `traefik` (`/tmp`), `backups` (`/tmp`). NOT applied to `keycloak`. See the keycloak-service comment block in the compose file for the rationale (upstream image auto-runs `kc.sh build` at start, which writes to `/opt/keycloak/lib/quarkus/`; making this work under read_only requires either a custom-built image with `‑‑optimized` flag or tmpfs covering the entire `/opt/keycloak/lib` tree, neither of which fits a Compose-template repo).
  - Resource limits (`deploy.resources.limits.memory` + `cpus`) on every service. Reservations also declared.
  - Explicit `user:` directive where the upstream image supports it: `keycloak` runs as `1000:0`, `traefik` as `0:0`. `postgres` and `backups` leave `user:` unset because the official postgres image's `docker-entrypoint.sh` handles user-switching internally (drops to uid 999 via `gosu` after chown'ing the data dir; forcing `user:` at compose-level fights that design).
- **BREAKING note:** Stacks running custom modifications that conflict with the hardened security context (e.g., extension volumes that need write access, custom binaries that use elevated capabilities) may experience startup failures. Standard deployments without modifications upgrade cleanly via `docker compose pull && docker compose up -d`. Migration path for incompatible customisations: pin to the previous commit (`git checkout 13e5a7b`) until your overrides are audited.

### Added

- README "Container hardening" section documenting the Phase 7 controls applied per service.
- README "Standardization reference" section cross-linking to the canonical runbook plus the eight-phase summary.
- TOC entries for both new sections.

### Validation

- All four services start healthy under Phase 7 hardening (verified locally on Docker Desktop arm64 + ubuntu-24.04 in CI).
- `backup-restore-e2e` job's seven-test suite passes against the hardened compose: `test_env_required`, `test_backup_created`, `test_backup_gunzip_ok`, `test_backup_sql_valid`, `test_backup_failure_detected`, `test_restore_roundtrip`, `test_prune_removes_old`.
- Production restore flow (stop keycloak → pre-restore snapshot → dropdb + createdb + restore → start keycloak → wait healthy → sanity query) verified end-to-end against a live stack with a marker-row insert pre-restore and absent-after-restore assertion. Keycloak reports healthy after restart with 88 tables in the public schema.

### Acknowledgments

- Phase 7 controls codified in [self-host-repo-hardening-runbook v1.3.0](https://github.com/heyvaldemar/self-host-repo-hardening-runbook).
- Audit identifying the Phase 7 gap on this repo: [`audits/keycloak-2026-04-28.md`](https://github.com/heyvaldemar/self-host-repo-hardening-runbook/blob/main/audits/keycloak-2026-04-28.md) in the runbook repo.

---

## Pre-1.0 changes (rolled up from previous `[Unreleased]` block)

The following entries were accumulated in `[Unreleased]` between PR #12 (2026-04-23) and the v1.0.0 cut today (2026-05-06). They are preserved here for narrative continuity:

### Fixed
- **`test_restore_roundtrip` race against the Keycloak DB pool.** The test
  ran `dropdb` directly against `keycloakdb` while the live Keycloak
  service still held connections through its JDBC pool. On runners where
  Keycloak's startup happened to land before the test reached the drop,
  Postgres rejected the operation with `database "keycloakdb" is being
  accessed by other users`. Passed intermittently in earlier CI runs
  because Keycloak's connection-pool establishment timing varied; surfaced
  as a hard failure on the 2026-05-04 weekly cron. Fix: pass `--force` to
  `dropdb` (Postgres 13+; available in `postgres:16`), which terminates
  active backends before dropping the database. The production restore
  script (`keycloak-restore-database.sh`) sidesteps the race by stopping
  Keycloak first; this test exercises the underlying primitives directly,
  so `--force` is the appropriate equivalent. No change to the test's
  semantic. The assertion that the marker row is absent after restore is
  unchanged.
- **Backup filename collision at sub-minute intervals.** Backup filenames
  use only minute granularity
  (`keycloak-postgres-backup-YYYY-MM-DD_HH-MM.gz`), so two cycles inside
  the same minute produced identical paths and the second overwrote the
  first. At production defaults (`INTERVAL=24h`) the bug is unreachable,
  but the new e2e test harness drives `INTERVAL=30s` and surfaced it on
  the first run: `test_backup_failure_detected` renamed the previously
  successful backup to `.failed` because pg_dump's partial output landed
  at the same filename. Fix: timestamp format extended to include seconds
  (`YYYY-MM-DD_HH-MM-SS.gz`). Prune glob pattern still matches. Restore
  script's example filename updated; README's expected-log-output example
  updated.
- **Compose interpolation bug in the `backups` service command.** PR #21
  introduced two local container-shell variables (`$BACKUP_FILE`, `$SIZE`)
  inside the `command: >-` block without `$$` escapes. Docker compose
  interpolated them at config time against the empty .env values and
  produced `BACKUP_FILE=""` at container runtime. Every backup cycle ran
  `pg_dump | gzip > ""` and emitted `Backup FAILED` with
  `sh: cannot create : Directory nonexistent`. Zero-byte files never landed,
  so the `backup-created` test case surfaced the regression on the first CI
  run. Fix: escape every container-shell reference in the command with `$$`
  (including the pre-existing `$KEYCLOAK_*` vars that happen to also appear
  in the `environment:` block). Added a block comment in the compose file
  explaining the escape convention so future edits don't reintroduce the
  same bug.

### Added
- **End-to-end backup/restore CI tests.** New `backup-restore-e2e` job in
  `deployment-verification.yml` runs `tests/e2e-backup-restore.sh` on every
  push, pull request, and the Monday weekly cron. Parallel to
  `deploy-and-test`. Backup/restore is orthogonal to HTTPS routing, so one
  failing doesn't mask the other; both fan out from `needs: lint` so the
  compose-up slot isn't burned on workflow-syntax errors. The job generates
  an ephemeral `.env` with short backup intervals
  (`INIT_SLEEP=10s`, `INTERVAL=30s`, `PRUNE_DAYS=7`) so the seven-test suite
  completes in <5 min wall-clock. `timeout-minutes: 15`, 
  `permissions: contents: read`, `docker compose down` in an
  `if: always()` teardown step.
- `tests/e2e-backup-restore.sh`: seven shellcheck-clean test cases that
  exercise every guard PR #21 landed: `test_env_required` (compose `${VAR:?}`
  gate), `test_backup_created` (cycle produces non-empty `.gz`),
  `test_backup_gunzip_ok` (archive is a valid gzip stream),
  `test_backup_sql_valid` (decompressed dump has `PostgreSQL database dump` +
  `CREATE TABLE`/`CREATE SCHEMA`), `test_backup_failure_detected` (stopping
  postgres produces a `*.failed` file and `Backup FAILED` log line),
  `test_restore_roundtrip` (insert marker → restore earlier backup → marker
  absent, proving restore is not a no-op), `test_prune_removes_old` (fake
  file with 14-day-old mtime is deleted on next prune cycle; recent backups
  preserved).
- `tests/README.md`: local-run instructions, test-case descriptions, and
  required `.env` timing knobs.
- README `Testing` section between Restoring and Security Notes; TOC updated.
- The `lint` job's shellcheck invocation now covers `tests/*.sh` in addition
  to repo-root `*.sh` so the e2e test runner is linted alongside the
  restore script.
- `.github/workflows/scorecard.yml`: OpenSSF Scorecard analysis workflow.
  Runs weekly on Tuesdays at 06:00 UTC (one day after the Monday deployment
  verification run), on every push to `main`, and on branch-protection-rule
  changes. Publishes results to the public OpenSSF API (scorecard.dev
  viewer) and uploads SARIF to the GitHub Security tab. All action pins
  are commit-SHA based, including the dereferenced commit SHA for the
  annotated-tag `ossf/scorecard-action@v2.4.3` (plain `@v2.4.3` tag-object
  SHA is rejected by Scorecard's imposter-commit verification).
- README badge for OpenSSF Scorecard, placed between the Deployment
  Verification and License badges.
- `LICENSE`: canonical MIT license text at repo root, `Copyright (c) 2021-2026 Vladimir Mikhalev (heyvaldemar)`.
- `SECURITY.md`: vulnerability disclosure policy, supported versions, supply-chain trust statement, and a callout for the pre-PR-#12 credential rotation advisory.
- `CHANGELOG.md`: this file, Keep-a-Changelog format.

### Changed
- **Backup/restore safety hardening.** Closes four HIGH-severity gaps in the
  backup + restore flow identified during the post-runbook-v1.2 audit. No
  functional regression. Existing backups remain restorable by the new
  script.
  - `keycloak-restore-database.sh` now sources `.env` so the DB name, user,
    and backup path match whatever is deployed (previously hardcoded to the
    defaults, which broke on customisation).
  - Script runs under `set -euo pipefail`; any failure mid-flow aborts with
    non-zero exit instead of silently continuing.
  - `gunzip -t` integrity check runs against the selected backup BEFORE the
    live database is touched. A corrupt archive is caught here, not mid-
    restore with a half-loaded DB.
  - Requires typing `DESTROY` to confirm the destructive operation. Any
    other input (including empty / accidental Enter) aborts without
    changes.
  - Takes a pre-restore snapshot of the CURRENT database state to
    `/tmp/pre-restore-<timestamp>.gz` inside the backups container BEFORE
    dropping the live DB. The snapshot path is printed; if the restore
    produces a broken DB, the script exits non-zero and prints the exact
    command to recover from the snapshot.
  - Post-restore verification: waits up to 2 minutes for Keycloak's
    healthcheck to report `healthy`, then runs a sanity query asserting
    the `public` schema has >0 tables. Either check failing prints the
    rollback-from-snapshot command and exits non-zero.
  - Selection input validated against the listed backup filenames:
    rejects typos and path-traversal ( `../` etc.).
- **Backup loop hardened in the `backups` compose service.**
  `pg_dump | gzip > file` now runs under `set -o pipefail`, so a `pg_dump`
  error fails the pipe instead of silently producing an empty gzip.
  Failed backups are renamed `*.failed` for post-hoc diagnosis instead of
  overwriting the next cycle. Each cycle emits one timestamped log line
  (`[TIMESTAMP] Backup OK: <path> (<bytes>)` or `... Backup FAILED`).
  The prune scope is restricted to `${KEYCLOAK_POSTGRES_BACKUP_NAME}-*.gz`
  (cannot delete unrelated files) and `PRUNE_DAYS=0` disables pruning
  entirely instead of deleting everything. `find -delete` replaces
  `find | xargs rm -f` for idiomatic correctness on empty input.
- README Backups + Restore sections expanded with observability command
  (`docker compose logs backups | tail -20` + expected output shape),
  off-host-replication override example, and an RTO/RPO table with
  tightening knobs.
- Deployment-verification workflow gained two new jobs:
  - **`lint`**: runs `shellcheck` (via `koalaman/shellcheck-alpine:stable`) on
    every `*.sh` in the repo root, and `actionlint` (via
    `rhysd/actionlint:1.7.12`) on every workflow YAML. Blocks `deploy-and-test`
    via `needs: lint` so CI fails fast on typos and footguns before burning
    the 15-minute compose-up slot.
  - **`scan-trivy`**: matrix job scanning each pinned upstream image
    (`postgres:16@sha256:…`, `traefik:3.2@sha256:…`,
    `quay.io/keycloak/keycloak:26.2.5@sha256:…`) for CRITICAL/HIGH fixable
    CVEs via `aquasecurity/trivy-action@v0.35.0`, uploading per-image SARIF
    to the GitHub Security tab under categories `trivy-postgres`,
    `trivy-traefik`, `trivy-keycloak`. Runs parallel to `deploy-and-test`
    with `continue-on-error: true`: findings don't block deployment but
    surface for triage via Dependabot digest bumps.
- Resolved pre-existing shellcheck warnings (SC2034, SC2086, SC2162) in
  `keycloak-restore-database.sh`; fixed the README `server.cfg` leftover
  phrasing. Both shipped in PR #18.
- README rewritten for evaluator-first audience. Replaces the prior affiliate-and-socials-heavy footer with a focused technical structure: badges, table of contents, "Why this stack?" comparison table vs manual install / Helm / other compose examples, Getting started quickstart, Features + Typical use cases, Supply chain trust, Production checklist (7-item deployment-readiness check), preserved Backups and Restore sections, Security Notes, compact maintainer footer (YouTube · Blog · LinkedIn). Removes: first-person bio, "My Courses", "My Services", Patreon tiers, affiliate kit.co links, crypto wallet addresses, Discord invite, octocat gif, footer SVG.
- Upstream images pinned by `sha256` digest in addition to tag in `.env.example`
  and the CI ephemeral `.env`. Three images are pinned:
  - `traefik:3.2@sha256:e561a37f…`
  - `postgres:16@sha256:71e27bf6…`
  - `quay.io/keycloak/keycloak:26.2.5@sha256:4883630e…`
  Docker compose now pulls the exact digest; silent upstream repushes cannot
  alter a given deployment. Dependabot's `docker` ecosystem (added in this
  release) auto-opens weekly PRs when upstream digests change.
- Dependabot gained a `docker` ecosystem to track upstream image digest bumps weekly, alongside the existing `github-actions` ecosystem. Both ecosystems now group minor/patch bumps into a single PR per week; major bumps continue to open individual PRs.
- GitHub Actions pinned by commit SHA instead of floating `@vN` tag, currently
  one action (`actions/checkout@de0fac2e…` # v6) in the deployment-verification
  workflow. Dependabot's `github-actions` ecosystem keeps the pin fresh.
- Deployment verification workflow hardened: explicit `permissions: contents: read`,
  `timeout-minutes: 15`, `concurrency` group keyed per-ref, weekly cron
  (`0 6 * * 1`) for upstream image drift detection, and `workflow_dispatch`
  trigger for manual runs. Workflow file renamed `00-deployment-verification.yml`
  → `deployment-verification.yml`.
- `SECURITY.md` Supply Chain Trust section synced with
  [self-host-repo-hardening-runbook v1.2](https://github.com/heyvaldemar/self-host-repo-hardening-runbook/releases/tag/v1.2.0)
  template. Replaces the stale "will migrate to immutable `@sha256:...` digests
  in an upcoming PR" language (that migration shipped in PR #14) with the
  current-state description: digests pinned in `.env.example`, Dependabot
  weekly bumps, CI weekly drift detection. Adds the GitHub-Actions-pinned-by-
  commit-SHA statement that the template now includes.

### Removed
- `.github/FUNDING.yml`: sponsor discovery moves to heyvaldemar.com. Aligns with the same decision applied across other heyvaldemar public repositories.

### Security
- Credentials untracked from `.env` in PR #12 (merged 2026-04-23). `.env.example` now ships `change_me_*` placeholders and the docker-compose `${VAR:?}` syntax fails fast if required variables are unset.

## Project history prior to this changelog

Earlier commits did not follow Keep-a-Changelog. Highlights:

- **2021 (initial commit):** Keycloak + PostgreSQL + Traefik with Let's Encrypt deployment template.
- **2021–2025:** iterative updates to image tags (Traefik 1.x → 3.x, Keycloak 15.x → 26.x, PostgreSQL), healthcheck hardening, backup container with pruning.
- **2026-04:** alignment with the supply-chain hardening track established by [heyvaldemar/aws-kubectl-docker](https://github.com/heyvaldemar/aws-kubectl-docker).

[1.3.0]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/releases/tag/v1.3.0
[1.4.0]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/releases/tag/v1.4.0
[Unreleased]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.15...HEAD
[1.9.15]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.14...v1.9.15
[1.9.14]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.13...v1.9.14
[1.9.13]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.12...v1.9.13
[1.9.12]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.11...v1.9.12
[1.9.11]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.10...v1.9.11
[1.9.10]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.9...v1.9.10
[1.9.9]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.8...v1.9.9
[1.9.8]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.7...v1.9.8
[1.9.7]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.6...v1.9.7
[1.9.6]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.5...v1.9.6
[1.9.5]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.4...v1.9.5
[1.9.4]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.3...v1.9.4
[1.9.3]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.2...v1.9.3
[1.9.2]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.1...v1.9.2
[1.9.1]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.26...v1.9.0
[1.8.26]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.25...v1.8.26
[1.8.25]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.24...v1.8.25
[1.8.24]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.23...v1.8.24
[1.8.23]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.22...v1.8.23
[1.8.22]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.21...v1.8.22
[1.8.21]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.20...v1.8.21
[1.8.20]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.19...v1.8.20
[1.8.19]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.18...v1.8.19
[1.8.18]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.17...v1.8.18
[1.8.17]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.16...v1.8.17
[1.8.16]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.15...v1.8.16
[1.8.15]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.14...v1.8.15
[1.8.14]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.13...v1.8.14
[1.8.13]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.12...v1.8.13
[1.8.12]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.11...v1.8.12
[1.8.11]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.10...v1.8.11
[1.8.10]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.9...v1.8.10
[1.8.9]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.8...v1.8.9
[1.8.8]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.7...v1.8.8
[1.8.7]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.6...v1.8.7
[1.8.6]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.5...v1.8.6
[1.8.5]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.4...v1.8.5
[1.8.4]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.3...v1.8.4
[1.8.3]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.2...v1.8.3
[1.8.2]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.7.8...v1.8.0
[1.7.6]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.7.5...v1.7.6
[1.7.5]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.7.4...v1.7.5
[1.7.4]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.7.3...v1.7.4
[1.7.3]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.7.2...v1.7.3
[1.7.2]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.4.0...v1.5.0
[1.2.0]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
