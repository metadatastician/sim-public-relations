<!--
SPDX-License-Identifier: CC-BY-SA-4.0
Copyright (c) Jonathan D.A. Jewell <j.d.a.jewell@open.ac.uk>
-->
# Contributing to PR Practice Lab

## Development setup

```bash
# Clone the repository
git clone https://github.com/metadatastician/sim-public-relations.git
cd sim-public-relations

# Install the pinned toolchain (Zig 0.16.0, just 1.56.0; see mise.toml)
mise install

# Verify setup (mise exec puts the pinned tools on PATH)
mise exec -- just build   # zig build
mise exec -- just test    # Zig tests, scenario validation and boundary canaries
```

Without mise, put Zig 0.16.0 and just 1.56.0 on `PATH` yourself and run
`just build` and `just test` directly.

### Repository Structure
```
sim-public-relations/
├── src/                 # Source code (Perimeter 1-2)
├── scenarios/           # Scenario data
├── tools/               # Scenario validation and boundary checks
├── docs/                # Documentation (Perimeter 3)
│   ├── architecture/    # ADRs, specs (Perimeter 2)
│   └── proposals/       # RFCs (Perimeter 3)
├── examples/            # Examples (Perimeter 3)
├── tests/               # Test suite (Perimeter 2-3)
├── .machine_readable/   # ALL machine-readable content (Perimeter 1)
│   ├── *.a2ml           # State files (STATE, META, ECOSYSTEM, etc.)
│   ├── bot_directives/  # Bot configs
│   └── contractiles/    # Policy contracts (k9, dust, lust, must, trust)
├── .well-known/         # Protocol files (Perimeter 1-3)
├── .github/             # GitHub config (Perimeter 1)
│   ├── CONTRIBUTING.md  # This file
│   ├── CODE_OF_CONDUCT.md
│   ├── SECURITY.md
│   └── workflows/
├── CHANGELOG.md
├── GOVERNANCE.adoc
├── LICENSE
├── MAINTAINERS
├── README.adoc
├── build.zig            # Zig build
├── mise.toml            # Pinned Zig and just
└── Justfile             # Task runner (Perimeter 1)
```

---

## How to Contribute

### Reporting Bugs

**Before reporting**:
1. Search existing issues
2. Check if it's already fixed in `main`
3. Determine which perimeter the bug affects

**When reporting**:

Include the following in your bug report:

- Clear, descriptive title
- Environment details (OS, versions, toolchain)
- Steps to reproduce
- Expected vs actual behaviour
- Logs, screenshots, or minimal reproduction

### Suggesting Features

**Before suggesting**:
1. Check the [roadmap](../docs/status/ROADMAP.adoc) if available
2. Search existing issues and discussions
3. Consider which perimeter the feature belongs to

**When suggesting**:

Include the following in your feature request:

- Problem statement (what pain point does this solve?)
- Proposed solution
- Alternatives considered
- Which perimeter this affects

### Your First Contribution

Look for issues labelled:

- [`good first issue`](https://github.com/metadatastician/sim-public-relations/labels/good%20first%20issue) — Simple Perimeter 3 tasks
- [`help wanted`](https://github.com/metadatastician/sim-public-relations/labels/help%20wanted) — Community help needed
- [`documentation`](https://github.com/metadatastician/sim-public-relations/labels/documentation) — Docs improvements
- [`perimeter-3`](https://github.com/metadatastician/sim-public-relations/labels/perimeter-3) — Community sandbox scope

---

## Development Workflow

### Branch Naming
```
docs/short-description       # Documentation (P3)
test/what-added              # Test additions (P3)
feat/short-description       # New features (P2)
fix/issue-number-description # Bug fixes (P2)
refactor/what-changed        # Code improvements (P2)
security/what-fixed          # Security fixes (P1-2)
```

### Commit Messages

We follow [Conventional Commits](https://www.conventionalcommits.org/):
```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

## Signed commits

Every commit that reaches the default branch must be signed; a ruleset refuses
unsigned pushes. Estate policy:
[SIGNING-POLICY](https://github.com/hyperpolymath/standards/blob/main/docs/SIGNING-POLICY.adoc).

- **People and interactive agents** sign with an SSH key registered on GitHub
  as a *signing* key (`gpg.format=ssh`, `user.signingkey=<key>.pub`,
  `commit.gpgsign=true`). The committer email must be verified on that account.
- **Apps, bots and workflows** never `git push` local commits. They write
  through the API (`createCommitOnBranch` or the estate `signed-push` action)
  so that GitHub signs each commit.
- Merge PRs with **squash**. The ruleset checks every commit on the PR branch,
  not just the result, so one unsigned commit blocks the merge. Re-create such a
  branch with signed commits (`git cherry-pick -S`) and open a new PR.
  Rebase-merge replays commits unsigned and is disabled.
