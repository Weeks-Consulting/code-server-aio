[← Project overview](../README.md)

## Build

Use a source checkout with a working Docker installation including Compose and
Buildx. Run all Just commands from the checkout, including from zsh.

### Just commands

All available recipes are listed here:

```sh
just                 # List commands
just install         # Install host build and test dependencies
just version         # Print shipped dependency versions (offline)
just build-version   # Print build/test tooling versions (offline)
just build-outdated  # Check build/test tooling for updates
just build-upgrade   # Review and update build/test tooling
just outdated        # List only outdated pins without changing files
just upgrade         # Look up latest versions, then confirm updates
just build           # Build the local test image
just run             # Build and run locally using .env, attached to logs
just check           # Check shell syntax and Compose configurations
just test            # Build once and run all local tests
just test-proxy      # Build and run only the proxy tests
just test-smoke      # Build and run only the startup/recovery tests
just test-backup     # Build and run only the backup/restore tests
just actions         # Run the GitHub Actions test job locally
just actions-list    # List workflow jobs without running them
```

`just install` prepares a development machine using Homebrew on Linux or macOS.
Without Homebrew, it lists missing dependencies and does not install packages. Docker must already
be installed. Homebrew supplies `act` along with the other host tools.
It does not install or launch a deployment; use [Install](installation.md#install) for
published releases and [Deploy](deployment.md#deploy) to start services.

Builds use code-server and Envoy version and checksum build args whose defaults in
`build/Dockerfile` are synchronized from `build/versions.json` by `just sync-pins`.
The manifest is not mounted into the build, so unrelated service image pin updates
preserve the package installation cache. Building the local test image needs no
`.env` or Cloudflare credentials.

For an experimental Docker build, override `CODE_SERVER_VERSION` or `ENVOY_VERSION`
with `--build-arg` and supply the matching `CODE_SERVER_SHA256_AMD64`,
`CODE_SERVER_SHA256_ARM64`, `ENVOY_SHA256_AMD64`, or `ENVOY_SHA256_ARM64` argument
for each architecture being built. Downloads always require a matching checksum.
For repository updates, change the manifest and run `just sync-pins` instead.

Code-server and Envoy download in independent stages, so changing one package
preserves the other's download cache. The runtime mounts those verified artifacts
for installation; temporary downloads do not enter the final image layers. Local
builds reuse BuildKit's cache. CI imports and exports an architecture-specific
GitHub Actions cache with `mode=max`, which includes intermediate download stages.
Publishing bypasses only the `runtime` stage cache, keeping Debian package upgrades
fresh while reusing pinned downloads. To reproduce that behavior locally, run:

```sh
docker buildx build --load --pull --no-cache-filter runtime \
  -f build/Dockerfile -t code-server-cloudflare:test .
```

APT cache mounts are not needed for this CI strategy: the GitHub Actions cache
does not automatically preserve cache mounts between runners.

To run the project locally, configure `.env` in the checkout (see
[configuration](configuration.md#setup)) with a dedicated development Cloudflare
tunnel and hostname, then run `just run`. It builds the local image and starts
code-server and the tunnel with logs attached.

`just run` prints its Compose project name. The name starts with
`code-server-aio-dev-` and is derived from the checkout's physical path, so
development volumes are reused when you run from the same checkout. If that
project already has containers or a network, the command stops before starting
anything. Press Ctrl-C to remove the development containers and network while
keeping the development volumes.

List running and stopped development containers with:

```sh
docker ps -a --filter label=io.github.weeks-consulting.code-server-aio.run-mode=development
```

Daemon-wide stop and cleanup commands are not provided. Development containers
belong to the `just run` project and are removed by pressing Ctrl-C in `just run`.
`./manage stop` acts only on a deployment configured with `manage configure` (the
project saved in `.manage.compose.json`), never on the development project.
Build images and Docker build cache are intentional outputs; disposable test
containers, volumes, and temporary files are cleaned up by their owning commands.

Override the local image tag with `just image=my-image:test test`. Test recipes
use isolated containers and temporary storage. CI runs the same scripts from
`build/tests/`, which can also be run directly, for example
`./build/tests/smoke.sh code-server-cloudflare:test`.

### Test details

Host unit tests use `python3 -m unittest discover -s build/tests -p "test_*.py"`.
New host tests follow `test_*.py`; container and topology programs use
`integration_*.py` and run through `just test-proxy`.

`just test-proxy` checks the real Envoy binary against disposable HTTPS signing keys
and a Unix-socket fixture: JWT claims, duplicate headers, email allowlist, TLS validation,
key rotation and outages, error pages, and WebSocket lifetime limits. It also starts
the production Compose topology with real code-server and a temporary JWKS service,
then checks access through the tunnel socket, isolation of the backend and admin
sockets, container restarts, and behavior while either service is unavailable.
No Cloudflare account or published host ports are needed.

`just test-backup` exercises both local archives and S3 uploads to a disposable,
digest-pinned RustFS server. The S3 test checks application stop/restart, the object
prefix and filename, encryption, and a restore with numeric ownership preserved.
It uses temporary credentials and storage with no published ports or real S3 account.
Run it directly with `./build/tests/backup-s3.sh code-server-cloudflare:test`.

The local backup suite also runs the real installed launcher against a running
backup sidecar. It holds one backup at an archive hook and verifies that a second
manual invocation waits on the same lock, covering both manual/manual and
scheduled/manual overlap. A stopped sidecar must reject a manual backup.

`just actions` uses the installed `act` to run the native amd64
or arm64 test job as a pull request (without publishing). Docker images and caches
remain. Supports Linux and macOS on amd64/x86_64 and arm64. Initial tests need Internet access.
The local runner mounts the repository and temporary test storage at paths
also accessible to sibling Docker containers.
On macOS, it uses the active Docker CLI endpoint for the host connection and
`/var/run/docker.sock` inside the Linux runner. Temporary test storage uses a
disposable Docker volume to preserve Linux ownership. The local run uses the
mounted checkout without a GitHub token and disables the GitHub build cache, which
GitHub-hosted runs keep. Neither uploads BuildKit build-record artifacts.
The wrapper disables act's automatic `.env` loading so deployment settings do not
override the workflow's test configuration.

The smoke test needs a cgroup v2 Docker host that allows `SYS_ADMIN`, `NET_ADMIN`, `SYS_PTRACE`, and
unconfined seccomp/AppArmor/system paths. It installs a pinned Homebrew revision
and a repository-defined test formula in a disposable workspace to verify
starting, persisting, and disabling a user service.
On macOS it uses named volumes to preserve Linux UID/GID ownership. On Linux it
also exercises an empty home bind mount. Temporary bind-mounted test
files are created in ignored `.test-tmp.*` directories under the checkout, which
must be shared with Docker. The restore test uses temporary volumes and encrypted
local archives, without S3.

Host scripts are checked as POSIX `sh` through one Debian/macOS CI matrix. Both
platforms use the same checkout and `build/tests/check.sh`; only package-manager
setup and macOS CLI plugin registration differ. Debian checks run in the pinned
Debian container; macOS checks run on the native runner. These are the only CI jobs
that run `check.sh`; the per-architecture image jobs run only the integration tests,
so run `just check` alongside `just actions` locally. Container builds and
integration tests use the same Linux workflow on both local host platforms via
`just actions`, with Docker Desktop socket and volume setup confined to the wrapper.

Release installer assets and their attested checksums upload only after the
multi-platform image is successfully published. Publication waits for both image
architectures and every host check. New releases stay in draft until all assets
are attached. Reruns verify existing assets and upload missing files that match
the release checksums. If an older partial release contains mismatched assets,
recover matching files or publish a new tag.
Bash is still used to check the container's Linux runtime scripts and the CI release
scripts in `build/ci/`, which the workflow calls and the unit tests exercise directly;
the version bundled with either host is sufficient.

### Dependency updates

`build/versions.json` holds shipped image and deployment dependencies: code-server, Envoy, the Debian slim base, cloudflared, and the backup service image. `just version`, `just outdated`, and `just upgrade` inspect, check, and update this group.

`build/build-versions.json` holds build/test tooling: GitHub Actions, the act runner image, and RustFS for backup tests. Use `just build-version`, `just build-outdated`, and `just build-upgrade` for this group. Debian CI and the restore helper share the shipped Debian slim base pin.

`just upgrade` requires Python 3 and Internet access. It prints current and latest upstream pins and asks `[y/N]` before changing files. Each upgrade command updates only its group, including package checksums for every supported architecture and image digests on their existing tag tracks. The build tooling command also updates GitHub Actions commit pins and version comments.
Files are
staged before replacement; write failures attempt to restore previous contents. A
process or host crash during replacement can still require recovery using Git. GitHub asset SHA-256 metadata is used when available; otherwise assets are downloaded and hashed. Set `GH_TOKEN` or `GITHUB_TOKEN` if needed for GitHub API rate limits. Lookup failures and a declined or unanswered prompt leave files unchanged. Review `git diff` and run `just test` afterward; rebuilding/redeploying is a separate step.

GitHub Actions remain pinned to full 40-character commit SHAs in `uses:`. During `just build-upgrade`, the latest stable release of each Action is resolved to its commit SHA; approval updates that hash and the adjacent release-version comment in every workflow occurrence. The version comment is informational; the commit SHA selects the code that runs. Actions are included in the build tooling confirmation prompt.

`just version`, `just outdated`, and `just upgrade` hide commit SHAs and image digests by default. `just outdated` checks the same upstream sources as `just upgrade`, lists only outdated dependencies with their current and latest versions, and reports when all pins are current. It never prompts or changes files, and skips package downloads needed only for checksum updates. It requires Python 3 and Internet access. A completed check exits successfully whether or not updates are available; lookup failures exit with an error.

The `build-` commands have the same output, confirmation, and offline behavior as their counterparts. Add `--hashes` to any dependency command to include commit SHAs and image digests: `just version --hashes`, `just outdated --hashes`, or `just upgrade --hashes`. Hash changes are still detected and reported as available updates when hashes are hidden.

Code-server packages are verified against `packages.code-server.sha256` in `build/versions.json`. When updating the `packages.code-server.version` entry in `build/versions.json`, update both architecture checksums from the upstream release metadata.

`just build`, `just run`, and the CI checks require package build-arg defaults, image digests, and Action SHAs
to match the manifests, even if a pin has been removed. The check includes the
smoke test and discovers workflows, Dockerfiles, Compose files, and shell scripts
under `build/`. Downloaded packages require checksums for every supported asset.
The workspace release tag and locally built image remain mutable by design.
Use `just sync-pins` to restore literal references from the manifests.

Actions and service images are pinned to immutable revisions; update those pins deliberately and run the integration suite. Host tools, including `act`, are managed by Homebrew.

