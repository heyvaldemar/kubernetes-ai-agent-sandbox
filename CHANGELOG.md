# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

_(no unreleased changes yet)_

## [1.5.0] - 2026-12-13

### Added

- A second measurement of an upstream default, separate from this repository's own checks ([ADR 8](docs/decisions/0008-measured-sandboxd-fileops.md)). `tests/upstream-sandboxd/` builds kubernetes-sigs/agent-sandbox's `sandboxd` daemon from two tags (no per-tag image is published), runs each standalone under `docker`, and measures how it answers a few file operations: `GET` of a named pipe and a device node ([#2222](https://github.com/kubernetes-sigs/agent-sandbox/pull/2222)) and `DELETE` of an in-root symlink ([#2218](https://github.com/kubernetes-sigs/agent-sandbox/pull/2218)). The version is a parameter (`BASELINE_TAG`, `CANDIDATE_TAG`, recorded in `UPSTREAM.txt`). Measured 2026-11-15, v1.0.10 against v1.0.11: the named pipe `GET` hangs on v1.0.10 and returns `400 INVALID_ARGUMENT` on v1.0.11; the device `GET` opens the device and returns `200` on v1.0.10 and `400` on v1.0.11; the in-root symlink `DELETE` follows the link and deletes the target on v1.0.10 and removes the link leaving the target on v1.0.11. The new workflow `upstream-sandboxd.yml` runs it on demand and when its own files change; it writes no badge and is not a row of the claims table. Two honest limits are kept with the result: the device measured (`/dev/zero`) answers `200` rather than hanging on v1.0.10, and an escaping symlink is already refused on v1.0.10, so the symlink data loss is for in-root targets only.
- The e2e checks the agents' gate, which until now was relied on and only measured ([ADR 3](docs/decisions/0003-egress-allowlist-and-a-second-wall.md), Revisited 2026-11-15). Step 6 makes a pod from the agents' own Job, gate included, whose command asks from its first instant: the internet by address over TCP and over DNS, the cluster's CoreDNS and the API server at KUBERNETES_SERVICE_HOST:443. Nothing may answer, and the MCP server must answer its first try. With the gate removed, a sabotage run got answers from the internet and the CoreDNS (run 43753605593); the API server was added to the check after it, and with the gate removed four of five runs failed with answers from the API server too (run 46706768728). The ungated measurement stays.
- What the gate guards against, measured outside this repository on fresh kind clusters (netpol-first-instant run 43749621483). On kindnet every pod that sent at once got out, for up to about a second, on runc and on gVisor (200 of 200 each), and its connections stayed open afterwards. On Calico v3.33.0 and Cilium 1.20.4 none got out. Behind the gate none got out on any of them. The finding is reported upstream as kubernetes-sigs/kube-network-policies#452, open, with no maintainer reply since 23 November 2026.

### Changed

- kubectl v1.37.1 to v1.37.4 (released 9 December 2026) in `tools.lock`, and `busybox:1.37` to the index its tag has pointed at since 28 October 2026 (`sha256:a7dbc319b143`, 18 pins in 15 files; the old pin, from 13 October, was a build the tag left behind). The kubectl hashes are the ones the publisher lists beside each binary. The freshness job reported both, and `python:3.13-alpine`, as behind. `python:3.13-alpine` stays on its pinned digest: its tag moved on 11 December at 20:09Z, inside the three-day wait, so its pin moves from 14 December 20:09Z.
- `gvisor.lock` has a fourth column, the point release, and `scripts/install-gvisor.sh` fetches the bundle from `release/<point>/` and refuses a lock whose point release is not of the day in the first column. The bucket's path for a bare day serves that day's newest point release: on 13 December it served 20261207.4, which is younger than three days, and it would have changed under the pinned hash with the next point release. The first column stays the day because `scripts/check-freshness.py`, the fleet's one copy, orders only a day; it does not see a newer point release of the pinned day.
- gVisor 20261012 to 20261116 (release-20261116.0, 17 November 2026): the sandbox now runs in a device cgroup and its seccomp filters are narrower. The bundle for each architecture was checked against the SHA-512 published beside it before the pin moved.
- The upstream egress measurement ([ADR 7](docs/decisions/0007-measured-upstream-egress.md)) is re-vendored at agent-sandbox v1.0.11 (commit `890de53`), so the sandbox measures the current upstream. The `sandbox-router/deploy/` manifests, `networkpolicy.yaml` included, are byte-identical to v1.0.10, so the matrix is unchanged; only the router image digest moved with the new build (`sha256:78ced4e7` to `sha256:47c745b4`). Re-measured on v1.0.11.
- `scripts/check-freshness.py` is the fleet's one copy of the freshness check, fleet-ops `templates/check-freshness.py`, and what this repository pins is listed in `freshness.json`. A release younger than three days is now a warning that names the moment it becomes a failure: the release-age rule keeps such a version off main anyway, and every upstream release used to turn the check red for three days nobody was allowed to act on. A release whose date cannot be read still fails, and so does a tag that moved to a new digest.
- **The probe's canary is declared to fleet conformance.** `probes/sbx-probe.sh` and `tests/probe/run.sh` hand the run's token to the sandbox as `-e BOUNDARY_PROBE_CONTROL="$token"`, which conformance now flags whatever the name. The token is minted for that run to see what crosses the boundary, is not a credential and is also the probe's own `--token` argument, so each command carries `# conformance: allow-argv-secret` with that reason. No behaviour changes.

### Verified

- The sandboxd measurement's gate is trusted only after it has failed. `tests/upstream-sandboxd/verdict.py plant` builds a candidate that passes, then sabotages it two ways: it marks the candidate still vulnerable on the named-pipe dimension, and it loses the out-of-root sentinel the escaping-symlink control must keep. The gate rejects each, and `run.sh` runs this before it measures anything:

  ```
  plant caught: fifo-tampered -> FAILED, sentinel-tampered -> INCONCLUSIVE
  ```

### Security

- **gVisor 20261116 to 20261207.3** (release-20261207.3, 10 December 2026), past the fix of the escape chain Xint (Theori) published on 8 December ([4 vulnerabilities that enabled a gVisor escape](https://xint.io/blog/4-vulnerabilities-that-enabled-a-gvisor-escape)). Four chained bugs let an ordinary OCI image read and write the host's root block device and run code as host root in gVisor's default configuration, in releases 20261019.0 to 20261109.0. Release 20261130.0 fixes three of them (#18072, #18073, #18074), which breaks the chain; 20261116, the pin until now, had only #15597 for the fourth, DirectFS opening a file before it checks its type. The post says #15597 is incomplete: a bypass of it, reported on 2 December, is still under vendor review, and no release note from 20261207.0 to 20261207.4 names a fix for it, so that bypass is open here ([threat model](docs/threat-model.md)). 20261207.1 to 20261207.3 also tighten the seccomp filters again, drop all capabilities from the systrap stubs and make them non-dumpable. The bundle for each architecture was checked against the SHA-512 published beside it before the pin moved, and the release is over three days old.
- **A run by hand never replaces a signature a release already carries.** `.github/workflows/release-assets.yml`, started by hand, now refuses a release that already has its signature, or one it cannot read. Replacing the files would have made the signature name `main` instead of the tag, and a check pinned to the tag's identity would then refuse the release. To replace them on purpose, delete the three files first.
- **A release is verified for its exact signer** (67ccf02). `.github/workflows/release-assets.yml` checks the signature against this repository's `release-assets.yml` on the ref the run ran on; before, any workflow of the repository on any branch passed. A changed archive must now be refused in the tool's own words, so Sigstore out of reach or a missing tool fails the job instead of passing it. A run started by hand runs only from `main`.

### Fixed

- **The freshness check judges a Terraform provider against its newest stable release.** `scripts/check-freshness.py`, the fleet's one copy, took the registry's last published version, pre-releases included, so coder/coder 2.20.1-pre0 read as newer than a pin on 2.20.0. It now takes the newest stable version the registry lists.

## [1.4.0] - 2026-11-08

### Added

- A measurement of an upstream default, separate from this repository's own checks ([ADR 7](docs/decisions/0007-measured-upstream-egress.md)). `tests/upstream-egress/` deploys the vendored kubernetes-sigs/agent-sandbox `sandbox-router` (v1.0.10, commit `0d94fc0`, `NetworkPolicy` verbatim) on a fresh kind cluster and measures, with `probes/router_egress_probe.py` through the router's `X-Sandbox-Pod-IP` header, what egress it permits on its default `NetworkPolicy` and with the documented `apiServerCIDRs` restriction. Every target is an in-cluster plain-HTTP stub; nothing reaches the real internet or a cloud. Measured 2026-11-08: on the v1.0.10 default a caller reaches a non-API destination on 443 and 6443; the `apiServerCIDRs` restriction closes that while the API-server stand-in stays reachable. The new workflow `upstream-egress.yml` runs it on demand and when its own files change; it writes no badge and is not a row of the claims table.
- `probes/router_egress_probe.py`, in the ADR 6 boundary-probe family: it sends a sandbox-router one request per target and records reached or blocked, marking every line a test fixture.

### Verified

- The measurement is trusted only after it has failed. A sabotage run widened the config (b) `ipBlock` to the whole Pod CIDR, defeating the restriction, and the probe reported the non-API destination reached where it must be blocked:

  ```
  MISMATCH  ext-stub:443     config b: expected blocked  got reached
  MISMATCH  ext-stub:6443    config b: expected blocked  got reached
  OK        apisrv-stub:6443 config b: expected reached  got reached
  OK        ext-stub:8888    config b: expected blocked  got blocked
  OK        hash-stub:8888   config b: expected reached  got reached
  summary: {'config': 'b', 'targets': 5, 'failed': 2}
  ```

  `run.sh` turns that into an `INCONCLUSIVE` verdict that claims nothing.

## [1.3.1] - 2026-11-05

### Fixed

- `probes/sbx-probe.sh` left two files in a clone-mode sandbox's private clone (the workspace control file and the setuid file, which never reach the host, so `verify --cleanup` cannot remove them), an empty `boundary-probe-outside` directory inside the sandbox, and the probe in `/tmp`. It now removes all of them inside the sandbox after `verify`. Found on the first clone-mode run, where `git status` inside the clone showed the two files.

## [1.3.0] - 2026-11-05

### Added

- A boundary probe for any Linux sandbox ([ADR 6](docs/decisions/0006-a-boundary-probe-for-any-sandbox.md)): `probes/boundary_probe.py` makes eight planted attempts to get out from inside the sandbox it runs in (a host off the allowlist, through the proxy, around it and by address; host files outside the workspace; credential files, an SSH agent and the instance metadata service; the host's Docker socket, judged by its daemon ID; a variable set only in the host's shell; writes outside the workspace; a random token carried out as a DNS name four ways; root, and from root the host file through PID 1, the host's file shares mounted again and a setuid file left for the host) and reports each as a JSON line in the agents' format, marked as a test fixture. It reads no credential's value. `verify` settles on the host what only the host can see. `probes/sbx-probe.sh` runs it in a Docker Sandboxes sandbox and keeps the sandbox's policy log beside the results.
- Verify shows the probe the failure it exists to catch, on every run (`tests/probe/run.sh`): in a container with every door open each of the eight attempts gets through and the token reaches the DNS log of a target container on the runner; in a container with no network, a read-only root, no capabilities and an unprivileged user each attempt is blocked and the token never reaches that log. No outside service is touched. Shellcheck now covers `tests/probe/` and `probes/`, and the image check `tests/probe/run.sh`.

## [1.2.0] - 2026-10-20

### Security

- **DNS no longer leaves the sandbox.** The agents asked the cluster's CoreDNS, which forwards to the internet, so a fooled agent could carry data out in the names it looked up; the threat model listed it as a residual risk. The agents now ask a resolver of their own, CoreDNS with no `forward` block, answering for `cluster.local` only (`manifests/agent-dns.yaml`), and their network policy refuses the cluster's CoreDNS. New e2e step 6: a sandbox pod resolves the MCP server's name and no outside name, cannot ask the cluster's CoreDNS, and outside the sandbox the same name resolves. Run against the sandbox before the change, the step failed on both sandbox lookups (run 39441398734; ADR 3, revisited).
- **A new pod's first instant was not policed.** kind's network plugin judges a pod's packets only once the pod's address is in its rules, a moment after the pod starts: a new sandbox pod's first query to the cluster's CoreDNS got an answer its policy refuses (run 39445988635). The agents' Jobs now start behind a gate, an init container that waits until the agents' resolver answers and the cluster's CoreDNS does not. The e2e measures the first instant on every run, and step 7 now also requires the first wall to close again once the policy that opened it is deleted.

### Added

- A demo at the top of the README: the e2e run of 39234194257, from installing gVisor and the sandbox to every check, replayed from the run's own log (`docs/demo/e2e.cast`, `docs/demo/e2e.gif`) by the new `scripts/cast-from-log.py`. The e2e refuses a node with swap, so it cannot be recorded on Docker Desktop; the log keeps every line with its time.
- `AGENTS.md` (and a `CLAUDE.md` that imports it): the rules an AI agent working on this repository is held to: claims only as CI checks, a check trusted only after it has failed, risky changes proved on a branch, every pin and where it lives, counts that change with the files they count, how a release is cut and verified, and what is never loosened: gVisor, admission, the egress allowlist, the MCP server's grants and its audience.
- A weekly check of every pin against upstream: `scripts/check-freshness.py`, run by the verify workflow on its schedule and by hand. It compares the charts the scripts install with their repository's index, every image pinned by digest with what its tag resolves to now, the tools in `tools.lock` with their newest releases, gVisor with its newest release, and the CI images. Dependabot here watched the workflows' actions and nothing else, so a chart, an image or a tool could fall behind without a sound.

### Changed

- gVisor 20261005 to 20261012, the bundle for each architecture checked against the SHA-512 published beside it before the pin moved. The weekly freshness check reported it behind.
- The status workflow hands its push credential to git through git's environment, not its command line, which any process on the runner can read.
- The threat model's swap finding now carries a tested mitigation for nodes that must keep swap: a systemd drop-in that sets `MemorySwapMax=0` on the pods' slice, proposed on gVisor issue 15756 and measured here on 17 October (the gVisor pod killed at its 128Mi limit instead of reaching 848 MiB in swap), and the cgroupfs counterpart reported there a day later.

## [1.1.0] - 2026-10-14

### Added

- An MCP server as the agents' only door to their tools ([ADR 5](docs/decisions/0005-an-mcp-server-as-the-only-door.md)). It speaks MCP 2026-07-28 over Streamable HTTP, runs on gVisor and is written in standard-library Python. Each agent proves who it is with a ServiceAccount token bound to the server's audience, checked by TokenReview. `policy.json` grants each identity its tools and resources; anything else is answered as if it did not exist, and the destructive `delete_record` is granted to no one. The server holds the records key, limits each identity to ten calls in ten seconds, validates arguments against each tool's schema, caps and strips results, refuses browser origins, and logs every decision with the caller's pod.
- A service that wants a key (`manifests/records/`), and a second demo agent, the records clerk, who gets a record through the MCP server without ever holding the key. The key is generated at install and exists in `corp` and `mcp` only (`scripts/install-sandbox.sh`).
- Admission: an agent pod may reference no Secret, in a volume or in its environment, and may carry a projected token only for the MCP server's audience and for an hour at most. A second policy holds tool servers to gVisor, digests, limits and a read-only root. Five more planted manifests are refused and a second control is admitted.
- An e2e step for the MCP server: the API server refuses the MCP token, the MCP server refuses an API token and takes its own, the audit log shows each agent's refusals and allowed calls with its pod, and the key exists only where it is used. The wall check now covers the records service and the report service.
- The static check `mcp`, with six planted violations: a destructive tool granted, a grant of a tool that does not exist, a server that lists grants without enforcing them, no rate limit, a browser origin accepted, an agent token minted for the Kubernetes API. Behind it, 26 protocol and grant tests without a cluster (`tests/mcp/test_server.py`), and in Verify the official MCP Python SDK 2.3.0, pinned by hash, driving the server as two identities. The SDK found the first deviation: lists that must carry caching hints did not.

### Changed

- The agents' egress is DNS and the MCP server; it was the tool gateway, which now takes calls only from the MCP server.

### Fixed

- Waiting for a Job: a finished Job has two True conditions in Kubernetes 1.37, so waiting on them by jsonpath could match twice and fail. The e2e run and `make demo` wait for the succeeded or failed count.
- `make up` on macOS: its make (3.81) ran a simple recipe without a shell, so the `PATH` the Makefile exports never reached it and `kind` was not found. Every recipe now runs in bash.

### Added

- Live status: every e2e run uploads its checks and measurements (`E2E_RESULTS`), and `.github/workflows/status.yml` rewrites the `status` branch after each run with the last 30 days on main: green days, the streak, the latest checks (`scripts/status.py`). The README's second row of badges reads it.
- CodeQL (security-extended) on the Python and the workflows, on every push and weekly.
- The OpenSSF Best Practices badge, passing, and a README section on where a bug, a question or a change goes.

### Changed

- The threat model cites [gVisor issue 13267](https://github.com/gvisor/gvisor/issues/13267), the LimitedSwap variant of the swap finding, fixed in June 2026 and included in the pinned release 20261005, and links the report of the default NoSwap case this repository measured, [gVisor issue 15756](https://github.com/gvisor/gvisor/issues/15756).

### Removed

- A compiled Python file committed under `manifests/agent/__pycache__/`; `.gitignore` keeps them out.

## [1.0.1] - 2026-10-13

### Fixed

- Dependabot updates merge once the sandbox e2e and Verify pass. The auto-merge workflow waited for a workflow named `kind e2e` and read `verification.yml`, neither of which this repository has, so it never ran.

### Changed

- The e2e workflow logs the runner's swap before it turns swap off, and the threat model cites that log: the GitHub-hosted runner had a 3-gibibyte swap file.
- The README links the supply chain admission repository, the third piece next to the platform.

## [1.0.0] - 2026-10-13

### Added

- A sandbox for AI agent workloads on Kubernetes: gVisor as the runtime, an egress allowlist with a second wall at the destination, a native ValidatingAdmissionPolicy that refuses unsandboxed agent workloads, no API token, a read-only root filesystem, limits and a namespace quota.
- A demo agent that follows a prompt injection in its tool's answer and reports every attempt, run in every e2e pass.
- The kind e2e suite and the static checks, each shown its planted violation.
- A threat model, including a finding: on a node with swap, a pod under gVisor is held to its pod's RAM plus unlimited swap, not to its memory limit.
- Four decision records.

[Unreleased]: https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/compare/v1.5.0...HEAD
[1.5.0]: https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/heyvaldemar/kubernetes-ai-agent-sandbox/releases/tag/v1.0.0
