# nginx-php-fpm

[![CI](https://github.com/CodeOpsMS/nginx-php-fpm/actions/workflows/ci.yml/badge.svg)](https://github.com/CodeOpsMS/nginx-php-fpm/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/CodeOpsMS/nginx-php-fpm?display_name=tag)](https://github.com/CodeOpsMS/nginx-php-fpm/releases)
[![Package](https://img.shields.io/badge/GHCR-nginx--php--fpm-blue)](https://github.com/CodeOpsMS/nginx-php-fpm/pkgs/container/nginx-php-fpm)

Maintained nginx and PHP-FPM Docker image with rootless execution, multi-platform builds,
and verified releases for `linux/amd64` and `linux/arm64`.

The `0.6.0` release is pinned to the official stable PHP 8.5.13
image. Configure applications using the runtime identity, volume paths, and port described
below.

**Start here:** [Docker Compose example](examples/compose/README.md) ·
[Migrate from richarvey/nginx-php-fpm](docs/migrating-from-richarvey.md) ·
[Migration walkthrough](docs/articles/migrating-to-a-maintained-php-container.md) ·
[Ask a question](https://github.com/CodeOpsMS/nginx-php-fpm/discussions)

| Stable release | PHP | nginx | Alpine | Published |
| --- | --- | --- | --- | --- |
| [0.6.0](https://github.com/CodeOpsMS/nginx-php-fpm/releases/tag/0.6.0) | 8.5.13 | 1.30.8 | 3.24 | 2026-11-29 |
| [0.5.0](https://github.com/CodeOpsMS/nginx-php-fpm/releases/tag/0.5.0) | 8.5.12 | 1.30.6 | 3.24.3 | 2026-10-23 |

The release includes native integration tests, SPDX SBOMs for both architectures, and
verifiable provenance. See the [maintenance policy](docs/maintenance.md) for security
updates and the distinction between stable releases and the rolling `main` preview.

## What is included

- PHP 8.5.13 FPM on Alpine 3.24
- nginx from Alpine's stable 1.30.x line (1.30.8 at release 0.6.0)
- Tini as PID 1 and a small supervisor for nginx and PHP-FPM
- PHP extensions: OPcache, bcmath, exif, GD (FreeType, JPEG, and WebP), intl, mbstring,
  mysqli, PDO MySQL, PDO PostgreSQL, Redis 6.3, soap, and zip
- A PHP-backed `/healthz` endpoint that verifies both nginx and PHP-FPM
- A fixed, unprivileged `www-data` user and group with UID/GID 82
- SBOMs, build provenance, and GitHub artifact attestations for published images

Full release tags are immutable. Daily tested `main` builds consume current Alpine 3.24
packages and provide a preview of subsequent updates; adopt a new stable release to
receive fixes in a version-pinned deployment.

The runtime intentionally excludes Composer, Git, Certbot, Xdebug, MongoDB, compilers, build
headers, arbitrary startup hooks, and source synchronization. Terminate TLS and ACME at a
reverse proxy or ingress.

## Quick start

For a complete application example, run this from a checkout of the repository:

```console
docker compose --file examples/compose/compose.yaml up --detach --wait
curl --fail http://localhost:8080/hello
```

The example mounts a small PHP application read-only, binds HTTP to localhost, and uses
the image's PHP-backed healthcheck. See its [README](examples/compose/README.md) for
configuration and shutdown commands.

Run the release with a read-only root filesystem:

```console
docker run --rm \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,nodev,mode=1777 \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  -p 8080:8080 \
  ghcr.io/codeopsms/nginx-php-fpm:0.6.0
```

Open <http://localhost:8080> or check readiness with:

```console
curl --fail http://localhost:8080/healthz
```

To serve an application, mount it read-only and set its absolute document root:

```console
docker run --rm \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,nodev,mode=1777 \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --mount type=bind,src="$PWD/public",dst=/srv/app,readonly \
  -e DOCUMENT_ROOT=/srv/app \
  -p 8080:8080 \
  ghcr.io/codeopsms/nginx-php-fpm:0.6.0
```

Every directory in the mounted path must be searchable by UID 82, and files must be readable
by UID 82. If the application writes data, give UID/GID 82 access only to dedicated writable
volumes; do not make the application tree broadly writable.

Existing NFS data may require a different non-root identity. Set Docker `--user 1000:101`
or Kubernetes `securityContext.runAsUser: 1000` and `runAsGroup: 101` to match the data's
existing ownership. The image keeps its default `82:82` identity and never changes volume
ownership. Use the image's built-in entrypoint to start nginx and PHP-FPM.
Give the selected identity a writable `/tmp`; keep application-specific writable directories
on separate volumes. Services and probes must target port 8080.

## Runtime contract

The image listens on `8080/tcp`, serves `/var/www/html` by default, and writes nginx access
logs to stdout and nginx/PHP errors to stderr. Requests that do not resolve to a static file
or directory are sent to `index.php` as a front controller. Set `NGINX_FRONT_CONTROLLER=0`
to return HTTP 404 for these requests instead (available since release 0.6.0).
Existing PHP scripts, directory indexes, and `/healthz` continue to work in either mode.
Dotfiles, including `.git`, are
denied. nginx and PHP version headers are disabled, and the default page never exposes
`phpinfo()`.

Configuration is validated before either service starts. Invalid values produce a diagnostic
on stderr and a non-zero container exit. The generated configuration is written atomically
beneath `/tmp/nginx-php-fpm`, then checked with `nginx -t` and `php-fpm -t`.
The PHP-FPM check does not dump configured environment values into startup logs.

### Environment variables

| Variable | Default | Accepted values |
| --- | --- | --- |
| `DOCUMENT_ROOT` | `/var/www/html` | Existing absolute directory, readable and searchable by UID 82 |
| `TZ` | `UTC` | Installed IANA timezone name, for example `Europe/Berlin` |
| `PHP_MEMORY_LIMIT` | `256M` | `-1`, `0`, or a positive integer with optional `K`, `M`, or `G` suffix |
| `PHP_UPLOAD_MAX_FILESIZE` | `64M` | `0` or a positive integer with optional `K`, `M`, or `G` suffix |
| `PHP_POST_MAX_SIZE` | `64M` | `0` or a positive integer with optional `K`, `M`, or `G` suffix |
| `PHP_MAX_EXECUTION_TIME` | `30` | Integer from `0` through `86400` |
| `PHP_DISPLAY_ERRORS` | `0` | `0` or `1` |
| `PHP_OPCACHE_ENABLE` | `1` | `0` or `1` |
| `PHP_OPCACHE_VALIDATE_TIMESTAMPS` | `0` | `0` or `1` |
| `NGINX_CLIENT_MAX_BODY_SIZE` | `64m` | `0` or a positive integer with optional `k`/`K`, `m`/`M`, or `g`/`G` suffix |
| `NGINX_FRONT_CONTROLLER` | `1` | `1` routes missing files/directories to `index.php`; `0` returns HTTP 404 (since 0.6.0) |

`PHP_POST_MAX_SIZE` and `NGINX_CLIENT_MAX_BODY_SIZE` should normally be at least as large as
`PHP_UPLOAD_MAX_FILESIZE`.

`GDFONTPATH` can be passed through to PHP for applications that load TrueType fonts by
relative name. Set it to the absolute directory containing the application's fonts, for
example `/var/www/html`. Prefer absolute font paths in application code. This is a GD
setting, not a generated image default; see the
[PHP font-path reference](https://www.php.net/manual/en/function.imagettftext.php).
For Kubernetes permissions, port mappings, and probes, see the
[Kubernetes migration example](examples/kubernetes/README.md).

### Configuration drop-ins

For settings beyond the environment contract, mount read-only `*.conf` or `*.ini` files into:

| Directory | Scope |
| --- | --- |
| `/etc/nginx/conf.d` | Additions in the nginx `http` context |
| `/etc/nginx/server.d` | Additions in the default nginx `server` context |
| `/etc/php/conf.d` | PHP INI overrides, loaded after generated values |
| `/etc/php-fpm.d` | PHP-FPM fragments, loaded after the generated pool |

PHP INI and PHP-FPM drop-ins use their normal last-value-wins behavior. nginx `conf.d` is for
HTTP-context additions; `server.d` can add server directives and override inherited HTTP
defaults where nginx permits it. Repeating a singleton nginx directive in the same context is
an error, not an override. Use a late lexical name such as `90-application.conf` or
`zz-application.ini` when ordering between files matters. Any malformed or conflicting drop-in
prevents startup. `/healthz` is reserved by the image and must remain reachable.

Example PHP override:

```ini
; zz-application.ini
memory_limit = 512M
date.timezone = Europe/Berlin
```

Example server override:

```nginx
# 90-application.conf
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

## Image tags

| Tag | Movement policy |
| --- | --- |
| `0.6.0` | Immutable release |
| `0.6`, `0`, `latest` | Move to the newest compatible release |
| `sha-<full-commit>` | Immutable image built from a successful push to `main` |
| `main` | Moves after successful pushes and daily fully tested rebuilds |

Release tags are assembled only from platform digests that completed the same native contract
suite and vulnerability scan. The release index contains exactly `linux/amd64` and
`linux/arm64`; 32-bit x86 is not supported.

Release preparation and publication are separate manual steps. Validate the prepared digests
with the consuming application before publishing; the publication step verifies and reuses
those exact images. See the [release procedure](CONTRIBUTING.md#releases).

For production, pin the manifest digest shown in the GitHub release:

```console
docker pull ghcr.io/codeopsms/nginx-php-fpm@sha256:<manifest-digest>
```

## Supply-chain verification

Install the [GitHub CLI](https://cli.github.com/) and verify the
image's GitHub artifact attestation against this repository:

```console
gh attestation verify \
  oci://ghcr.io/codeopsms/nginx-php-fpm:0.6.0 \
  --repo CodeOpsMS/nginx-php-fpm
```

Each GitHub release also contains SPDX JSON SBOMs for both platform images. CI blocks fixable
`HIGH` and `CRITICAL` vulnerabilities. A temporary exception must name the CVE, explain the risk
decision, link a tracking issue, and include an expiration date.

## Development

The local entry points mirror CI:

```console
make lint
make test
make coverage
docker build --tag nginx-php-fpm:test .
make integration IMAGE=nginx-php-fpm:test
make examples IMAGE=nginx-php-fpm:test
```

`make coverage` enforces 100% line coverage for the instrumentable first-party configuration
logic. See [CONTRIBUTING.md](CONTRIBUTING.md) for tool requirements and pull-request policy.

For external application testing before merge, maintainers can dispatch `CI` on a review
branch with `publish_candidates=true`. Download the `platform-amd64` and `platform-arm64`
artifacts after the full run succeeds and use their exact `digest-*` references. This mode
publishes digest candidates and attestations without moving `main` or any release tag.

## Automated maintenance

Dependabot checks the production and coverage-runner Dockerfiles, every GitHub Action pin, and
the build-only Composer pin for the phpredis extension daily. Composer and its metadata are never
copied into the runtime.
Patch and digest updates wait three days, minor updates wait seven days, and security updates
bypass cooldown. Patch and minor updates are squash-merged only after the full `CI / gate`
check succeeds. PHP 8.6 or newer and all major updates require maintainer review.

The scheduled CI rebuild updates only `main`, allowing Alpine security updates to reach the
rolling image after the same amd64/arm64 test matrix. Versioned release tags are never rebuilt
or overwritten.

## Community and adoption

Use [Discussions](https://github.com/CodeOpsMS/nginx-php-fpm/discussions) for questions
and ideas. For a concrete migration problem, open a
[migration help request](https://github.com/CodeOpsMS/nginx-php-fpm/issues/new?template=migration-help.yml).
If you have tried the image, share an
[adoption report](https://github.com/CodeOpsMS/nginx-php-fpm/issues/new?template=adoption-report.yml)
with the version, architecture, and what worked or needed changes.

The [adoption guide](docs/adoption.md) explains how reports become documented migration
examples and how maintainers measure interest without treating image pulls as active users.

## License

Copyright © 2026 CodeOpsMS contributors. This project is licensed under
[GPL-3.0-or-later](LICENSE).
