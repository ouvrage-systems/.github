# Meeting Notes: 2026-08-01 — Forge Strategy, Dual-Forge Pipeline, and Serious Game Integration

## Metadata
* **Date**: August 1, 2026
* **Participants**: `@gpineda` (Lead Architect & Systems Engineer), `@Antigravity` (AI Coding Assistant)
* **Status**: Decided & Documented
* **Location / Repository**: `github.com/ouvrage-systems/.github`

---

## 1. The Dual-Forge Strategy: Evolution from GitHub to Sovereign GitLab

To balance developer onboarding (DevEx) and the contribution graph ("green wall") with our long-term digital sovereignty dogma, we established a two-phased forge pipeline:

```text
================================================================================
  PHASE 1: AMORÇAGE (GitHub-First / Pull Mirroring)
================================================================================
  [ GitHub-Systems (SSoT) ]  ──► (GitHub Webhook / Pull Sync) ──► [ GitLab-Systems ]
  - Developers commit to GitHub.                                  - Acts as mirror.
  - Verification & green squares are native.                      - Runs isolated CI/CD.
================================================================================

================================================================================
  PHASE 2: AUTONOMIE (GitLab-First / Push Mirroring)
================================================================================
  [ gitlab.ouvrage.io (SSoT) ] ──► (PAT / SSH Push Mirror) ──► [ GitHub-Systems ]
  - Self-hosted by the e.V. association.                       - Read-only mirror.
  - Active development & group permissions (core/labs).        - Green squares remain active!
================================================================================
```

### Phase 1: Community Bootstrapping (GitHub-First)
* **SSoT (Single Source of Truth)**: Hosted on GitHub organizations (`ouvrage-systems`, `ouvrage-systems-labs`).
* **CI/CD & Mirroring**: A mirroring group is configured at `gitlab.com/ouvrage-systems` using **Pull Mirroring**. GitLab pulls changes automatically from GitHub to run the custom, secure CI/CD runners on our isolated infrastructure.
* **Developer Experience**: Contributors submit pull requests directly on GitHub, maintaining their public contribution graphs natively.

### Phase 2: Sovereign Transition (GitLab-First)
* **SSoT**: Switched to a self-hosted instance at `gitlab.ouvrage.io` managed by the Ouvrage association (e.V.).
* **Mirroring**: The self-hosted GitLab CE/EE instance handles **Push Mirroring** natively, pushing commits automatically to the `github.com/ouvrage-systems/*` mirrors.
* **The "Green Wall" Sync**: Commits pushed from GitLab to GitHub preserve the author's Git metadata (name and email). As long as contributors link their GitLab commit email as a secondary verified email on their GitHub account, GitHub natively registers these commits in their public contribution graph.

---

## 2. The "Serious Game": `aml-connect` Autonomy

To prove the real-world utility of Ouvrage tools in hybrid/legacy environments (the "soutes"), we integrate the `aml-connect` project as an independent testing ground.

* **Absolute Separation**: `aml-connect` must have **zero dependency on Ouvrage** in its namespace, branding, or directory structure. It is hosted autonomously at `gitlab.com/aml-systems/` to simulate a real-world corporate client (AML Systems).
* **The Legacy Baseline**: The project represents a port crane cab control system dating from 1995–2010 (relative includes, MSVC 2008 compatibility, raw Makefiles, and supervisord/SysVinit).
* **Modernization Pipeline**: Modernization is executed "by seasons" (checkpoints) in a virtual multi-repo workspace. We import `Ocalque` annotations, `Relieur` document parsers, and `Ostrom` sandboxed stream runtimes to compile, test, and build the legacy C/C++ codebase without modifying the core legacy code itself.
* **Educational Value**: Anyone can clone the `aml-connect` repository at a specific season checkpoint to learn systems engineering (e.g. dismantling the Apache Scoreboard shared memory IPC).

---

## 3. Document Classification & Routing

We locked in the routing rules for all documents to ensure organization-wide cleanliness:
1. **Global Strategy (Org Level)**: Stored in the `.github` repository under `.github/governance/meetings/` (e.g. naming conventions, forge setups, association models).
2. **Technical Specifications (Repo Level)**: Stored in the local repository under `ouvrage-{project}-go/architecture/meetings/` (e.g., AST structures, Pratt parser engine specs).

---
*Meeting recorded by `@Antigravity` in partnership with `@gpineda`*
