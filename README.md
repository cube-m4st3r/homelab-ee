# homelab-ee

[![ci](https://github.com/cube-m4st3r/homelab-ee/actions/workflows/ci.yml/badge.svg)](https://github.com/cube-m4st3r/homelab-ee/actions/workflows/ci.yml)

Ansible **execution environment** (EE) for [my homelab](https://github.com/cube-m4st3r/homelab): a container image with
Ansible, every collection and every tool a playbook run needs. Locally, in CI and on the hosts, every run uses the same
pinned versions.

```text
ghcr.io/cube-m4st3r/homelab-ee
```

## What's inside

| Part | Version | Defined in |
| --- | --- | --- |
| Base image | Fedora 44 | `execution-environment.yml` |
| ansible-core | 2.22.1 | `execution-environment.yml` |
| ansible-runner | 2.4.3 | `execution-environment.yml` |
| Collections | `containers.podman`, `community.general`, `ansible.posix`, `cube_m4st3r.homelab` | `requirements.yml` |
| Python packages | `ansible-lint` | `requirements.txt` |
| System packages | `git`, `openssh-clients` | `bindep.txt` |

Renovate opens a PR when any of these pins has a new version.

## Use it

With [ansible-navigator](https://ansible.readthedocs.io/projects/navigator/), from the `homelab` repo (its
`ansible-navigator.yml` already points here):

```bash
ansible-navigator run playbooks/site.yml --syntax-check
```

Or directly:

```bash
podman run --rm -it -v "$PWD:/runner/project:Z" -w /runner/project \
  ghcr.io/cube-m4st3r/homelab-ee:latest ansible-playbook playbooks/site.yml --syntax-check
```

> **macOS:** SSH agent forwarding into the container doesn't work with Podman on macOS (a known
> ansible-navigator limitation), so runs that SSH into hosts fail there. Use the EE for linting and syntax checks on
> the Mac, and for real runs in CI or on Linux hosts.

## Tags

| Tag | Meaning |
| --- | --- |
| `latest` | Latest build of `main` (rebuilt every Monday for security fixes) |
| `1.2.3`, `1.2`, `1` | Releases from `v*` Git tags |
| `sha-abc1234` | One exact build |

Pin a release or a `sha-` tag where reproducibility matters.

## Build locally

```bash
pipx install ansible-builder
ansible-builder build --tag homelab-ee:local
```

## How it's built

[`ci.yml`](.github/workflows/ci.yml) runs pre-commit and then the shared
[`container-image.yml`](https://github.com/cube-m4st3r/.github/blob/main/.github/workflows/container-image.yml) workflow:

1. `ansible-builder create` generates the build context from `execution-environment.yml`.
2. The image is built and scanned with Trivy. A fixable critical vulnerability fails the build.
3. On `main` and `v*` tags only: pushed to GHCR, signed with cosign (keyless) and given a build provenance attestation.

Pull requests build and scan, but never publish.

Verify an image:

```bash
cosign verify ghcr.io/cube-m4st3r/homelab-ee:latest \
  --certificate-identity-regexp '^https://github.com/cube-m4st3r/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## License

[MIT](LICENSE)
