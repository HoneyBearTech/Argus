# Dependencies and vulnerability management

How Argus chooses, obtains, tracks and updates what it's built from, and what
happens when one of those
dependencies has a vulnerability.

Argus' dependencies are almost all **container images**: the upstream images its
own images are built
from, and the exporter images the compose files run. The rest are the GitHub
Actions in its workflows and
the Python tools its checks and tests use, plus Debian packages for hardware
exporters. The agent applies base-package updates. The Intel GPU image adds
`intel-gpu-tools`, `python3-bcrypt` and the Python exporter to its Debian base;
the other images primarily add configuration to their upstream bases.

## Choosing a dependency

A new component must:

- be open source under an OSI-approved license compatible with redistributing it
  in an image (see
  "Licenses" below);
- be actively maintained (releases in the last year, security issues answered)
  and widely used, preferring
  the upstream project's official image (Grafana, Prometheus, Loki and
  blackbox_exporter come from their
  maintainers);
- publish versioned images for linux/amd64 and linux/arm64 (an amd64-only
  exporter, like the Plex one,
  runs only on hosts that need it);
- need no more access than read-only credentials for the service it watches;
- be worth it: no component is added for something a few lines of configuration
  can do.

## Obtaining dependencies

All dependencies are fetched by standard tooling from their official registries,
pinned so that a build
always gets the same bytes:

- **Dependency:** Upstream base images (Grafana, Prometheus, blackbox_exporter,
  Loki, Alloy)
  - **Declared in:** [`images/*/Dockerfile`](../images/),
    [`agent/Dockerfile`](../agent/Dockerfile)
  - **Pinned by:** version tag and multi-arch digest
  - **Fetched by:** Docker / BuildKit

- **Dependency:** Debian base and `intel-gpu-tools`, `python3-bcrypt` for the
  Intel GPU exporter image (linux/amd64 only)
  - **Declared in:**
    [`images/intel-gpu-exporter/Dockerfile`](../images/intel-gpu-exporter/Dockerfile)
  - **Pinned by:** base-image digest; packages receive Debian updates at build
    time, without fixed package versions
  - **Fetched by:** Docker / BuildKit and apt from the Debian archive

- **Dependency:** Exporter images (pihole-exporter, unpoller, snmp-exporter,
  exportarr, qbittorrent-exporter, gitlab-ci-pipelines-exporter,
  prometheus-pve-exporter, tdarr-exporter, Varken, Plex exporter, NVIDIA GPU
  exporter)
  - **Declared in:** [`docker-compose.yml`](../docker-compose.yml),
    [`agent/compose.yml`](../agent/compose.yml)
  - **Pinned by:** version tag (the Plex exporter by digest)
  - **Fetched by:** Docker Compose

- **Dependency:** `prometheus-ipmi-exporter`, `freeipmi-tools` and `sudo` on
  monitored servers (not in Argus' images)
  - **Declared in:**
    [`deploy/ipmi/setup-ipmi-exporter.sh`](../deploy/ipmi/setup-ipmi-exporter.sh)
  - **Pinned by:** Debian stable's package; the script's sudo rules are checked
    against `1.10.0-2+b4` and it stops on another version
  - **Fetched by:** apt, from the Debian archive (security updates through the
    server's own updates)

- **Dependency:** `prometheus-node-exporter` on servers without the agent whose
  add-in GPU Argus reads (not in Argus' images)
  - **Declared in:**
    [`deploy/hwmon/setup-node-exporter.sh`](../deploy/hwmon/setup-node-exporter.sh)
  - **Pinned by:** Debian stable's package, without its recommended collectors
  - **Fetched by:** apt, from the Debian archive (security updates through the
    server's own updates)

- **Dependency:** Images used only by CI (promtool, linters, Trivy)
  - **Declared in:** [`.github/workflows/`](../.github/workflows/)
  - **Pinned by:** version tag, and digest for most
  - **Fetched by:** Docker

- **Dependency:** Images of the GitLab copy's pipeline (Python, Docker CLI, git,
  promtool, Alloy, blackbox_exporter, hadolint, actionlint)
  - **Declared in:** [`.gitlab-ci.yml`](../.gitlab-ci.yml)
  - **Pinned by:** version tag and digest
  - **Fetched by:** GitLab Runner (Docker executor)

- **Dependency:** GitHub Actions
  - **Declared in:** [`.github/workflows/`](../.github/workflows/)
  - **Pinned by:** full commit SHA (version in a comment)
  - **Fetched by:** GitHub Actions

- **Dependency:** Python check and test tools (pytest, coverage, ruff, yamllint,
  PyYAML)
  - **Declared in:** [`requirements-dev.in`](../requirements-dev.in) →
    [`requirements-dev.txt`](../requirements-dev.txt)
  - **Pinned by:** exact version and SHA-256 hashes
    (`pip-compile --generate-hashes`)
  - **Fetched by:** `pip install --require-hashes --no-deps`

Released Argus images carry an SBOM listing every package in them
([verifying-releases.md](verifying-releases.md)).

## Tracking dependencies

When its integration is enabled, **Renovate** follows
[`renovate.json`](../renovate.json): it checks all day every Monday
in the `America/Chicago` timezone (it runs only every few hours, so a shorter
window can pass without a run), opens labeled pull requests, and maintains a
Dependency Dashboard. Minor and patch updates across all managers share one
pull request; major updates receive an additional `major` label. Dependency and
security labels remain enabled.

Renovate merges its pull requests by itself (squash) once every check on the
pull request has passed. Because `main` has no required status checks, GitHub's
own auto-merge is off (`platformAutomerge: false`): Renovate does the merge on
its next run, after the checks are green. A new version waits 3 days after its
release before it is proposed (`minimumReleaseAge`, with `timestamp-optional` so
a registry that reports no release date doesn't hold an update back forever).
Fixes for vulnerability alerts and image rebuilds (a new digest under the same
tag) skip the wait. A new major version of an image in the Compose files or the
Dockerfiles is kept manual: Renovate opens its pull request and a maintainer
merges it, after reading the release notes. Everything else merges the same way.

Maintainers should verify that the Renovate integration is installed and
review Settings → Code security for overlapping update automation: keep
*Dependabot alerts* and disable *Dependabot security updates* when Renovate owns
update PRs. These are ongoing manual checks; the policy file does not establish
installation status or remote settings.

- **Files and declarations:** `agent/Dockerfile`, `images/*/Dockerfile`
  - **Renovate manager:** Docker
  - **Notes:** Dockerfile base images; Dockerfile paths are explicitly included

- **Files and declarations:** `docker-compose*.yml`, `agent/compose.yml`,
  `logs/compose.yml`
  - **Renovate manager:** Docker Compose
  - **Notes:** Tracks external exporter images; Argus release defaults use the
    release custom manager below

- **Files and declarations:** `.github/workflows/*.yml` action `uses:`
  references
  - **Renovate manager:** GitHub Actions
  - **Notes:** Minor and patch updates join the global nonmajor group

- **Files and declarations:** `.pre-commit-config.yaml` repository `rev:` pins
  - **Renovate manager:** pre-commit (explicitly enabled)
  - **Notes:** Tracks all seven hook repositories through the native manager

- **Files and declarations:** `requirements-dev.in`, `requirements-dev.txt`
  - **Renovate manager:** pip-compile
  - **Notes:** Explicitly matches the compiled `requirements-dev.txt` output and
    reads its header to regenerate hashes from `requirements-dev.in`, using the
    recorded Python version. The independent pip_requirements manager is disabled
    to avoid updating the compiled file separately. Lock-file maintenance refreshes
    the unversioned source requirements and their transitive dependencies.

- **Files and declarations:** `.gitlab-ci.yml` `image:` and nested `image.name:`
  - **Renovate manager:** GitLab CI
  - **Notes:** Explicitly included; Renovate covers all top-level and nested
    declarations

- **Files and declarations:** Literal third-party image operands in `docker run`
  commands in `.github/workflows/ci.yml` and `scan.yml`
  - **Renovate manager:** Regex custom manager
  - **Notes:** Matches only the listed image operands, extracts normalized
    digests, and supports digest-only and coupled tag/digest updates

- **Files and declarations:** `.env.example`, `docker-compose.yml`,
  `logs/compose.yml`, `agent/compose.yml` release selectors
  - **Renovate manager:** Regex custom manager using GitHub releases
  - **Notes:** Tracks the shared `HoneyBearTech/Argus` release, strips the `v`
    prefix, and updates all eight default version values together

The workflow shell manager updates existing digests independently or together
with tags when Renovate supplies a new digest. A tag update without a new digest
retains the existing digest. Tag-only operands stay tag-only; digest pinning is
disabled for this custom manager. Replacement preserves the surrounding shell
commands. Dockerfile and Compose digests remain covered by their native
managers. `argus-*:source`,
`argus-*:ci`, and `argus-intel-gpu-exporter:ci` are local build outputs and are
excluded from registry updates.

The configurable Argus release defaults `${ARGUS_VERSION:-0.9.0}`,
`${ARGUS_AGENT_IMAGE:-...}`, and `${ARGUS_INTEL_GPU_EXPORTER_IMAGE:-...}`
select release `0.9.0`, matching `ARGUS_VERSION=0.9.0` in `.env.example`.
Override these values in `.env` to select another release or registry. The
release custom manager keeps all eight defaults synchronized without adding a
`v` to container tags. Published and local `argus-*` images remain excluded
from registry updates; the release manager owns the published defaults instead.
There are no independent image-valued `.env` declarations, Ansible image fields,
or roles in this repository.

Renovate merges these pull requests once every check has passed, including
"Dashboards + config", the check that catches changes that affect provisioning
or config behavior. Keep related image tags synchronized across
Dockerfiles, Compose, GitLab CI,
and workflow shell commands where comments identify a shared image. Update the
Grafana README badge with its
image bump.

## Policy for vulnerabilities in dependencies

Known vulnerabilities are found by:

- the weekly **image scan**
  ([`.github/workflows/scan.yml`](../.github/workflows/scan.yml)): Trivy scans
  all six Argus images for HIGH and CRITICAL vulnerabilities that have a fix
  available, and reports each
  one as a
  [code scanning alert](https://github.com/HoneyBearTech/Argus/security/code-scanning);
- **GitHub security alerts** for the GitHub Actions and Python tools;
- upstream security advisories for Grafana, Prometheus, Loki and Alloy, which
  the maintainer follows.

Each finding is triaged within 14 days:

1. **If a fixed upstream release exists**, bump to it (a Renovate pull request
   usually already does),
   test it in the sandbox and merge. A fix for an exploitable critical or
   high-severity vulnerability goes
   out in a patch release within 30 days; others go out with the next release.
2. **If upstream hasn't released a fix**, assess whether the vulnerable code is
   reachable in Argus'
   deployment (which ports are published, who can send it input, which features
   Argus uses). If it is
   exploitable, mitigate it in Argus' configuration where possible (for example
   by not publishing a port
   or turning a feature off) and say so in the release notes; otherwise dismiss
   the alert with the reason.
   Either way, it's fixed by a bump when upstream ships one.
3. **If a component is abandoned** and keeps accumulating vulnerabilities,
   replace it or rebuild it from
   source with patched dependencies.

### Current findings

As of 14 October 2026 (main after 0.6.0, with Grafana 13.2.4): 28 open code
scanning alerts, which are five
vulnerabilities repeated across the images' Go programs. All five are denial of
service (CPU or memory
exhaustion, or a crash); none allows code execution or data access.

- **Go standard library, CVE-2026-78667** (`net/http`: many small ranges in a
  `Range` header make
  `FileServer`, `ServeContent` and `ServeFile` burn CPU), **CVE-2026-78669**
  (`net/http` and
  `golang.org/x/net/http2`: excessive HTTP/2 `SETTINGS` frames) and
  **CVE-2026-97031** (`crypto/tls`:
  repeated ECH outer extensions exhaust a TLS server's memory). Fixed in Go
  1.26.9 and 1.27.2 and
  `golang.org/x/net` 0.60.0. They're in Prometheus and promtool (v3.15.0), Loki
  (3.7.8), Alloy in the agent
  (v1.20.1), blackbox_exporter (v0.29.0) and the three datasource plugins
  Grafana keeps; each is that
  project's latest release, and none has been rebuilt with the fixed Go yet.
  Assessment: **CVE-2026-97031** needs a Go TLS server, and none of Argus' Go
  programs terminates TLS
  (Grafana sits behind the reverse proxy, which isn't Go). **CVE-2026-78669** on
  the server side needs
  HTTP/2, which Go only speaks over TLS unless a program turns on h2c, so the
  plain-HTTP listeners
  (Prometheus, Loki, blackbox_exporter, the exporters) aren't affected; as a
  client, Prometheus, Alloy and
  blackbox_exporter only talk to the targets and URLs the operator lists, so a
  hostile target could at worst
  slow the prober down. **CVE-2026-78667** affects Prometheus, whose web UI
  serves its static files with
  `ServeContent`: someone who can reach port 9090 could burn its CPU. Argus runs
  on a trusted network, and
  with a password set (`prometheus-web.yml`,
  [security.md](security.md#requiring-a-password-for-prometheus))
  Prometheus answers nothing without it. Loki serves no files; Alloy's own HTTP
  server listens on the host's
  loopback only; the Grafana plugins talk to Grafana over a local channel, not
  the network. Fixed by the
  dependency updates once upstream ships builds with the fixed Go; the alerts stay
  open until then.
- **gRPC-Go, CVE-2026-84445**, in Grafana's bundled Prometheus datasource
  plugin: **fixed by Grafana
  13.2.4**, which also fixes four of Grafana's own vulnerabilities
  (CVE-2026-15577, CVE-2026-33374,
  CVE-2026-93294, CVE-2026-95502). Argus' image keeps removing the bundled
  plugins it doesn't use, which
  also leaves out the Tempo plugin and its two findings.
- **argus-agent**: Alloy's Go findings above; none in its Ubuntu base, whose
  security updates the image
  applies at build time.

## Licenses

Every dependency must be under an OSI-approved open source license that allows
redistribution in an
image (Apache-2.0, MIT, BSD, MPL-2.0 and similar). Grafana and Loki are
AGPL-3.0: Argus redistributes
their unmodified images (with configuration files added), which the AGPL allows;
their source is available
from their upstream projects. Argus' own files are MIT-licensed.

## Policy for findings from static analysis (SAST)

CodeQL analyses the Python code and the workflows on every pull request and
weekly, and ruff runs the
bandit security rules on the Python code in CI. A CodeQL finding of medium
severity or higher is fixed
before the next release, or, if it is a false positive, dismissed in code
scanning with a written reason.
A ruff finding fails CI; a deliberate exception is a per-line `noqa` with the
reason next to it.

## Published vulnerabilities

Vulnerabilities in Argus itself are published as GitHub security advisories, as
described in
[SECURITY.md](../SECURITY.md#published-vulnerabilities).
