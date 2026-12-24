# Contributing

Thank you for your interest in contributing to the T-CaaS Go Library!

## Code of Conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). By
participating you agree to uphold it.

## Reporting Issues

- **Bugs and feature requests:** open a GitHub issue with a clear description
  and, for bugs, a minimal reproduction.
- **Security vulnerabilities:** never open a public issue; follow
  [SECURITY.md](SECURITY.md).

## Development Setup

Requirements: Go (version from `go.mod`), `make`, and optionally
[`reuse`](https://reuse.software/) (or `uvx`/`pipx`) for license checks.
All other tools (golangci-lint, setup-envtest, govulncheck, go-licenses) are pinned
in `hack/tools/` Go modules (tracked by Dependabot) and installed into `./bin`
automatically. Other tool versions live in `versions.env`.

```bash
make all   # tidy-check, fmt, vet, lint, test, test-examples, reuse-lint, vuln, licenses, fuzz
```

## Pull Requests

1. Fork the repository and create a topic branch from `main`.
2. Keep changes focused; one package or concern per PR.
3. Use [Conventional Commits](https://www.conventionalcommits.org/) for
   commit messages and PR titles (`feat(ssa): ...`, `fix: ...`, `chore: ...`).
4. Make sure `make all` passes locally.
5. Fill out the pull request template.

### Requirements for new packages and APIs

- Live under `pkg/<name>/` with a package doc comment.
- Godoc on **every** exported identifier.
- Unit tests (target > 80% coverage); envtest-based tests where API-server
  semantics matter (SSA, status subresource, conflicts, field managers).
- At least one `Example` test (rendered on pkg.go.dev).
- A runnable sample under `examples/<name>/` that is built and tested in CI.
- Dependencies limited to the standard library and the Kubernetes,
  controller-runtime, OpenTelemetry and Prometheus ecosystems. Never import a
  consumer repository.
- Generic APIs — no operator-specific types, names or behaviour.
- Breaking changes must be called out in the PR description (see the
  versioning policy in [README.md](README.md#versioning)).

### Projections

The `Projections` workflow uses
[githubnext/projections](https://github.com/githubnext/projections) to show what
a pull request changes beyond its diff. A second workflow posts the result as
one comment with images and links to interactive viewers. There is no comment
when no projection changes. The definitions are in `.github/projections/<id>/`:

| Projection | Shows |
|---|---|
| `public-api` | Exported Go API of `pkg/`; each change is marked breaking, additive or compatible |
| `redfish-public-api` | The same for the nested module `pkg/redfish` |
| `go-dependencies` | Modules that the root `go.mod` requires. Rules: never gofish or `pkg/redfish`; direct dependencies only from the ecosystems in [AGENTS.md](AGENTS.md#rules) |
| `redfish-go-dependencies` | Modules that `pkg/redfish/go.mod` requires |
| `workflow-ci` | Jobs of `ci.yml` |

To add a direct dependency outside the allowed ecosystems, add an exception with
its justification to `.github/projections/go-dependencies/rules.yaml`.

A change never fails the check. A broken structural rule or a projection that
cannot be extracted does, and `all-checks-green` then blocks the merge.

To run it locally, install the
[Projections CLI](https://github.com/githubnext/projections/blob/main/docs/setup/install.md)
and Go. `--trust` runs code from the checkout, so use it only on code you
have reviewed:

```bash
projections compare --all --trust origin/main...HEAD   # what your branch changes
projections view --trust                               # interactive viewer
projections check -p go-dependencies --no-render
```

The last command checks the rules and their tests. When you add a rule, add
cases to `rules.test.yaml` beside it. If it is the first rule of a projection,
also add that projection to the `projections check` step of the workflow.

Dependabot updates Projections. The version is written only in the `uses:`
lines: the workflow reads the CLI version from the comment behind the SHA, so
keep that comment when you edit the line. Changes to
`projections-pull-request.yml` take effect only after they are merged, because
GitHub runs it from `main`.

The comment needs a `Projections` run for the base commit. Dependabot
auto-merges do not start one, so the comment can say that it waits for the base
branch. The job summary of the pull request's `Projections` run always lists
the changes.

### Licensing

Run `make licenses` to check production and test dependency licenses in every
module, and `make fuzz` for a short run of the IP arithmetic and subdivision
fuzzers. CI runs both checks.

All files must be [REUSE](https://reuse.software/) compliant. Go files start with:

```go
// SPDX-FileCopyrightText: 2026 Deutsche Telekom AG
//
// SPDX-License-Identifier: Apache-2.0
```

Other files are covered by globs in [REUSE.toml](REUSE.toml). Run
`make reuse-lint` before pushing.

By contributing you agree that your contributions are licensed under the
Apache License 2.0.
