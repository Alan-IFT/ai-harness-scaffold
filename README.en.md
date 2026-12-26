<div align="center">

# ai-harness

**A verifiable delivery process for AI coding tools that survives switching tools and sessions.**

[![selftest](https://github.com/Alan-IFT/ai-harness-scaffold/actions/workflows/selftest.yml/badge.svg)](https://github.com/Alan-IFT/ai-harness-scaffold/actions/workflows/selftest.yml)
[![Release](https://img.shields.io/github/v/release/Alan-IFT/ai-harness-scaffold)](https://github.com/Alan-IFT/ai-harness-scaffold/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![Platform: Windows (Git Bash)](https://img.shields.io/badge/platform-Windows%20(Git%20Bash)-lightgrey)

[简体中文](README.md) | English

</div>

ai-harness is a development process you install into a project: rule documents, Bash gate scripts and process templates. A task pool collects requests, three gates (plan, verify, review) control delivery, and files in Git carry the work from one tool or session to the next. It has no server and no runtime dependencies.

**The rules, templates and gate messages are all in Chinese.** There is no English version, so your AI tool will read and produce Chinese process documents unless you tell it otherwise. The gate scripts also match Chinese field names in those documents. This page is a summary; [README.md](README.md) has the full details, in Chinese.

## Getting started

Requirements:

- Windows with Git Bash. macOS and Linux are not supported. If your AI tool's `bash` is WSL, the gate scripts run there too, but Git is configured separately on each side, so a verification made on one can show as stale on the other, and your check command runs inside WSL. If your AI tool cannot start `bash` inside its sandbox, see "Before you use it" below.
- Git and access to GitHub.
- An AI tool that can read `AGENTS.md` and run bash. Tested with Claude Code and Codex.

In your project, send this to your AI tool. The same sentence covers new projects, existing projects and upgrades:

```
Make a full clone of https://github.com/Alan-IFT/ai-harness-scaffold.git in a temporary directory and follow its skill/SKILL.md to install the ai-harness scaffold into the current project, or upgrade it to the latest version if it is already installed.
```

There is no install command. The AI works out which case applies, installs the latest tag and checks the result. Projects installed from v2.1.3 onward can upgrade later with just "upgrade the scaffold to the latest version".

## How it works

You state requests in plain language and the AI runs the process. Each request becomes a Spec that passes three gates before it is archived:

```mermaid
flowchart TB
    subgraph P1["Plan"]
        direction LR
        A["Request"] --> B["Task pool"] --> C["Spec"] --> G1(["g1"])
        G1 -- fail --> C
    end
    subgraph P2["Build"]
        direction LR
        D["Code"] --> V["Formal verification"] --> G2(["g2"])
        G2 -- fail --> D
    end
    subgraph P3["Review"]
        direction LR
        R["Separate review"] --> G3(["g3"]) --> E["Archive"]
    end
    P1 -- pass --> P2
    P2 -- pass --> P3
    P3 -- critical issues --> P2
```

- **g1 plan**: the original request, acceptance criteria and plan are filled in, and no open questions remain.
- **g2 verify**: all tasks are done and the configured check passed against the current code. Any code change afterwards invalidates the result.
- **g3 review**: a context that did not write the code reports zero critical issues. Requests that touch data, permissions, releases or architecture also need a person's decision.

To switch tools, have the new one run `bash scripts/ai-resume.sh owner`. It summarizes gate status, the current Spec's progress and uncommitted changes.

A request that should not wait for the one in progress runs in parallel in a separate Git worktree, placed under `.worktrees/` inside the project by default (or outside the project when preconditions are not met). Every worktree works on one Spec at a time and shares the task pool kept in the main worktree; formal verification runs one at a time across worktrees, as long as they all use the same kind of `bash` (Git Bash and WSL do not see each other's lock); a Spec is archived in the main worktree after its branch is merged. The AI follows `.agents/skills/parallel.md` for this. It applies to an ordinary repository layout. When the first line of `git worktree list` says `(bare)`, or that directory has no `scripts/ai-task-pool.sh`, the scripts ignore the other worktrees and each one keeps its own task pool: a bare repository with added worktrees, `--separate-git-dir`, a project that is itself a submodule, or a main worktree where the scaffold is not installed yet.

## Architecture

The scaffold does not keep running. The AI installs the template into your project, and every AI tool then reads the same rules and runs the same scripts:

```mermaid
flowchart TB
    SC["Scaffold repository<br/>skill/SKILL.md, template/"]

    H["AI tool<br/>Claude Code, Codex and others"]

    subgraph P["Your project"]
        L1["Rules<br/>AGENTS.md, .agents/skills/"]
        L2["Mechanism<br/>scripts/"]
        L3["Configuration<br/>harness/"]
        L4["State<br/>process/, MEMORY.md, docs/architecture/, Git"]
    end

    SC -- read by version on install and upgrade --> H
    H -- reads --> L1
    H -- runs --> L2
    H -- reads and writes --> L4
    L2 -- reads limits and check command --> L3
    L2 -- checks and advances --> L4
```

## Before you use it

- The gates run locally. They catch mistakes but are not a security boundary.
- `ai-verify.sh` runs the `CUSTOM_CHECK` command from `harness/verify.conf`. Read that file before running the scripts on a project you don't trust.
- **Windows sandbox limitations**: Some AI tools using workspace sandboxes (such as AppContainer) may fail to start Git Bash or WSL `bash`, or may make `.git` read-only. If Git Bash fails to start, check your Git for Windows version first: support for running inside AppContainer was added starting with the 2.98 prerelease (not tested by this repository). When your AI tool supports running inside WSL2 and your project's dependencies allow it, you may consider keeping the project on the WSL2 Linux filesystem (reduction in approval prompts not tested); do not mix Git Bash and WSL for parallel verification (they do not see each other's lock and Git configs differ, as noted above; this does not mean Linux is supported). When the common Git directory is not writable, `ai-verify.sh` runs without a lock, so stagger parallel verifications manually. Do not disable the sandbox to work around this.

## Feedback and license

Open an [Issue](https://github.com/Alan-IFT/ai-harness-scaffold/issues) for bugs and ideas. Discuss in an Issue before sending a pull request. Report security problems through [private vulnerability reporting](https://github.com/Alan-IFT/ai-harness-scaffold/security/advisories/new).

[MIT](LICENSE).
