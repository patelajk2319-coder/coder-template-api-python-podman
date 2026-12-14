# coder-template-api-python-podman

Coder workspace template for [api-python-podman](https://github.com/patelajk2319-coder/api-python-podman) — rootless Podman on Coder.

## Prerequisites

- A reachable Coder URL, admin credentials, a `coderd` API token
- GitHub external auth configured on the control plane
- Workspaces node pool running `smarter-device-manager` — rootless Podman
  needs `/dev/fuse`

```bash
brew install terraform coder go-task shellcheck
```

## Quick Start

```bash
git clone https://github.com/patelajk2319-coder/coder-template-api-python-podman.git
cd coder-template-api-python-podman
cp .env.example .env   # fill in values — each one is commented
task up                # validate, then push the template
task workspace          # provision a workspace (first time needs GitHub auth in browser)
task logs                # tail startup logs
```

## Network Isolation

Each workspace Pod can only reach the Coder control plane directly and
everything else through a per-workspace Squid proxy (allowlisted domains
only), enforced by a NetworkPolicy. Pick kernel isolation (`none` or
`gvisor`) at workspace creation — `gvisor` needs the platform's team
cluster to have gVisor installed (`coder-demo-eks`).

Defaults to `gvisor`: every workspace runs Claude Code against the AI
Gateway, an agent with arbitrary shell access, so kernel-level containment
is the sane default rather than opt-in. `none` stays available for anyone
trading that off for speed — it skips the sandboxed-kernel overhead and the
`/dev/mqueue` workaround gVisor needs for Podman's nested `crun`. The
sibling Docker/dind template (`coder-template-api-python`) can only run
`none`: `dockerd` needs netfilter/iptables, which gVisor's `runsc` doesn't
implement.

## Local API Access

```bash
coder port-forward <workspace-name> --tcp 8000:8000
```

## Commands

| Task | Description |
|---|---|
| `task up` | Validate, then push the template |
| `task template` | Push/update the template, versioned from `VERSION` |
| `task workspace` | Provision a workspace (`NAME=<name>`) |
| `task logs` | Stream startup logs from the active workspace |
| `task validate` | `terraform fmt`/`validate` + shellcheck |
| `task release` | Tag and push `VERSION` as a git release |
