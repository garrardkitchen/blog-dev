---
title: "Twelve hours to patch: how I built CVE Hunter, and how you can prove it works"
date: 2026-12-13
draft: false
description: "How CVE Hunter turns a 12-hour critical-CVE SLA into minutes of impact assessment, previewed fixes and pull requests, plus 52 public repositories you can use to check every claim yourself."
summary: "A 09:00 Log4Shell advisory, a 12-hour SLA and forty repositories. How CVE Hunter answers 'am I affected, what is the fix, can I prove it?', and a 52-repository testbed to check it."
featured: true
tags: ["engineering", "security", "cve", "vulnerability management", "cve hunter", "ai", "devsecops"]
---

<!-- ADDED-BY-BLOGGER: OPENING (start) -->
> [!Abstract]
> **The quick summary:** A critical advisory lands at 09:00, the SLA is twelve hours, and you own forty repositories. This post walks through how I built CVE Hunter to answer *am I affected, what is the fix, and can I prove it?* in minutes rather than hours, and then hands you 52 deliberately vulnerable public repositories so you can test every claim before you trust it with your own code.
>
> **What you will learn:**
> - Why a CD pipeline alone struggles to meet a remediation SLA 🕘
> - How CVE Hunter goes from impact assessment to a reviewable pull request 🛠️
> - When it fixes by rule and when it asks an AI assistant 🤖
> - How the testbed judges each run, including the check that does not take CVE Hunter's word for it 🧪
>
> **Why it matters:** Vulnerability response is rarely lost on the fix; it is lost on the hunt. This has worked for me as a way to spend the twelve hours reviewing and shipping instead of grepping and sighing.

---
<!-- ADDED-BY-BLOGGER: OPENING (end) -->

<!-- SOURCE BODY (start): docs/blog/twelve-hours-to-patch.md from garrardkitchen/cve-hunter-testbed, unchanged apart from image paths img/ -> /blog/img/ -->
*By Garrard Kitchen, December 2026*

It is 09:00. A message lands from the Vulnerability Management team in Security Operations (SecOps):

> **Security advisory: critical.** CVE-2021-44228 (Log4Shell) in `org.apache.logging.log4j:log4j-core`. CVSS 10.0. Listed in the CISA Known Exploited Vulnerabilities (KEV) catalogue. Confirm whether any of your applications are affected and remediate within the **12-hour SLA**. Report back with evidence.

You own forty repositories. Some are in a CD pipeline. Some are a script someone wrote two years ago that still runs every night. You have three questions, and twelve hours to answer all of them:

1. **Am I affected?** Which repositories, which files, which versions?
2. **What is the fix?** Is it a safe patch, or a major upgrade that breaks the build?
3. **Can I prove it?** What do I send back to SecOps?

I built CVE Hunter because answering those questions by hand takes most of the twelve hours. This post shows what it does, how it does it, and then gives you 52 public repositories, each with known vulnerabilities, so you can check every claim yourself before you trust it with your own code.

> **Get CVE Hunter for Windows** from the [Microsoft Store](https://apps.microsoft.com/detail/9pc0qvv3grq1?hl=en-GB&gl=GB).

## Contents

| Section | What it covers |
| --- | --- |
| [The problem](#the-problem) | Why a CD pipeline alone does not meet a 12-hour SLA |
| [What CVE Hunter is](#what-cve-hunter-is) | The server, the desktop app, and the feeds |
| [The 12 hours, step by step](#the-12-hours-step-by-step) | Impact assessment to pull request, with timings |
| [Rule fixes and AI fixes](#rule-fixes-and-ai-fixes) | When it fixes by rule, and when it asks an assistant |
| [Strengths](#strengths) | What it does that a scanner alone does not |
| [Supported ecosystems](#supported-ecosystems) | Every package manager, runtime and image type |
| [Prove it yourself: the testbed](#prove-it-yourself-the-testbed) | The 52 repositories and exactly which CVEs each contains |
| [How each run is judged](#how-each-run-is-judged) | The five checks, and the one that does not trust CVE Hunter |
| [Other scenarios](#other-scenarios) | Beyond the emergency advisory |
| [Securing CVE Hunter itself](#securing-cve-hunter-itself) | Its own CVEs, the tools it runs, the code it builds, and its logins |
| [Limits](#limits) | What it does not do |
| [Get CVE Hunter](#get-cve-hunter) | Install it from the Microsoft Store |

## The problem

A CD pipeline proves a build and ships it. It is not built to meet a remediation SLA:

- It learns about a CVE only when a job next runs. A scan fails or a promotion stops.
- Someone still has to find the vulnerable version, write the patch, and open the review.
- A repository that is not in a pipeline is invisible to it.
- A fix that needs a new major version breaks the build, and that work lands on whoever is on call.

The slow part of a 12-hour SLA is not the merge. It is the hours before it: finding every affected repository, working out the right version, editing manifests and lockfiles, fixing code broken by a major upgrade, and collecting evidence.

## What CVE Hunter is

CVE Hunter has two parts, both running on your machine:

- A **Rust server** that keeps a local SQLite copy of OSV, NVD, GitHub Security Advisories, CISA KEV and FIRST EPSS current, and streams every change. The CVE id is the one the MITRE CVE Program assigned, and the dashboard heatmap reads the CVE Program's `cvelistV5` list, so its counts cover every published CVE record.
- A **desktop app** (Tauri v2, for macOS, Windows and Linux) that scans your repositories, alerts you the moment a new advisory matches something you ship, and prepares the fix on a new branch with a pull request or merge request on GitHub, GitLab (including self-hosted) or Azure DevOps.

It never touches `main`. Every fix is a branch and a pull request that a person reviews.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'darkMode': true, 'background': '#070b1a', 'fontFamily': 'ui-sans-serif, system-ui, sans-serif', 'fontSize': '15px', 'lineColor': '#67e8f9', 'primaryTextColor': '#f8fafc'}}}%%
flowchart LR
  subgraph Identity["🆔 CVE identity"]
    MITRE["MITRE CVE Program<br/>cvelistV5 · assigns the id"]
  end
  subgraph Feeds["🌐 Feeds"]
    OSV["OSV<br/>package versions"]
    NVD["NVD<br/>CVSS · CPE · CWE"]
    GHSA["GitHub Advisories<br/>earlier than OSV"]
    KEV["CISA KEV<br/>exploited now"]
    EPSS["FIRST EPSS<br/>exploit odds"]
  end
  subgraph Local["💻 Your machine"]
    SRV["🦀 CVE Hunter server<br/>SQLite + live feed"]
    APP["🖥️ Desktop app<br/>scan · match · fix"]
  end
  REPOS[("📁 Your repositories")]
  PR["🔀 Branch + pull request<br/>GitHub · GitLab · Azure DevOps"]

  MITRE -. "CVE id" .-> NVD
  MITRE -- "heatmap counts" --> SRV
  OSV & NVD & GHSA & KEV & EPSS --> SRV
  SRV -- "new advisory" --> APP
  REPOS -- "scan" --> APP
  APP --> PR

  classDef mitre fill:#0e7490,stroke:#67e8f9,stroke-width:3px,color:#ecfeff
  classDef feed fill:#6d28d9,stroke:#c4b5fd,stroke-width:2px,color:#f5f3ff
  classDef srv fill:#155e75,stroke:#22d3ee,stroke-width:2px,color:#ecfeff
  classDef app fill:#047857,stroke:#6ee7b7,stroke-width:2px,color:#ecfdf5
  classDef repo fill:#1d4ed8,stroke:#93c5fd,stroke-width:2px,color:#eff6ff
  classDef pr fill:#b45309,stroke:#fcd34d,stroke-width:2px,color:#fffbeb
  class MITRE mitre
  class OSV,NVD,GHSA,KEV,EPSS feed
  class SRV srv
  class APP app
  class REPOS repo
  class PR pr
  style Identity fill:#06161c,stroke:#67e8f9,stroke-width:2px,color:#cffafe
  style Feeds fill:#140818,stroke:#e879f9,stroke-width:2px,color:#fae8ff
  style Local fill:#071820,stroke:#22d3ee,stroke-width:2px,color:#cffafe
  linkStyle 0 stroke:#67e8f9,stroke-width:2px
  linkStyle 1 stroke:#67e8f9,stroke-width:2px
  linkStyle 7 stroke:#67e8f9,stroke-width:2px
  linkStyle 8 stroke:#93c5fd,stroke-width:2px
  linkStyle 9 stroke:#fcd34d,stroke-width:2px
```

| Dashboard | Live feed and CVE detail |
| --- | --- |
| ![Dashboard](/blog/img/dashboard.png) | ![Live feed and CVE detail](/blog/img/feed.png) |

## The 12 hours, step by step

This overview shows the whole SLA window. Each numbered box is a step below. Step 4 covers one repository and, with Patch all, every repository.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'darkMode': true, 'background': '#070b1a', 'fontFamily': 'ui-sans-serif, system-ui, sans-serif', 'fontSize': '15px', 'lineColor': '#67e8f9', 'primaryTextColor': '#f8fafc'}}}%%
flowchart LR
  A["📣 SecOps advisory<br/>CVE + 12h SLA"] --> S0["0️⃣ Import<br/>every checkout"]
  S0 --> S1["1️⃣ Look up<br/>the CVE"]
  S1 --> S2["2️⃣ Impact<br/>which repos"]
  S2 --> S3["3️⃣ Fix now<br/>preview"]
  S3 --> S4["4️⃣ Branch + PR<br/>or Patch all"]
  S4 --> S5["5️⃣ Major?<br/>AI repair"]
  S5 --> S6["6️⃣ Evidence<br/>back to SecOps"]

  classDef ask fill:#9f1239,stroke:#fda4af,stroke-width:2px,color:#fff1f2
  classDef find fill:#155e75,stroke:#22d3ee,stroke-width:2px,color:#ecfeff
  classDef fix fill:#047857,stroke:#6ee7b7,stroke-width:2px,color:#ecfdf5
  classDef ai fill:#5b21b6,stroke:#ddd6fe,stroke-width:2px,color:#f5f3ff
  classDef done fill:#b45309,stroke:#fcd34d,stroke-width:2px,color:#fffbeb
  class A ask
  class S0,S1,S2 find
  class S3,S4 fix
  class S5 ai
  class S6 done
```

### 0. Bring every repository under watch (once, before the day it matters)

**Import** (sidebar, or `⌘K` / `Ctrl+K`) takes a folder, such as `~/source`, and lists every git checkout under it that CVE Hunter is not watching yet, including nested ones. Tick the rows and each is scanned. A repository does not need to be in a pipeline. A local folder is enough.

This is what makes the impact assessment fast. CVE Hunter already knows what every repository depends on, down to the lockfile, the Dockerfile stage and the runtime pin.

### 1. Look up the CVE (minute 1)

Press `⌘K`, type `CVE-2021-44228`, and the advisory opens. It shows the CVSS gauge and vector, the EPSS score and percentile, a **KEV** banner with its due date and whether it is used in ransomware, the affected and fixed version ranges, and the references.

If the advisory is new, you may already know about it: CVE Hunter chimes and raises an OS notification the moment a new advisory matches a scanned repository, and raises a separate alert when one of your dependencies is added to KEV.

### 2. Impact assessment: which repositories? (minutes 1 to 15)

The same page lists **the repositories it hits**, with the version each one has. That list is your answer to "are we affected?".

If some repositories were scanned a while ago, **Scan repos** rescans them all from that page. Each finding shows severity, EPSS, KEV and the fixed version. **Export SBOM** on a repository page produces a CycloneDX document if SecOps wants the full inventory.

### 3. Fix now: preview every file the fix will change (minutes 15 to 30)

**Fix now** on the advisory opens the affected repository with the matching findings already ticked and the fix preview open. The preview has three tabs:

- **Changes**: every finding, its file, the package, and from → to, labelled **patch**, **minor** or **major**.
- **Diff**: a unified diff of each file.
- **Full file**: the proposed contents with changed lines marked.

![Fix preview diff](/blog/img/fix-preview-diff-demo.png)

Two things happen before the preview is shown, and both matter for trust:

1. **The package manager runs for real**, in a temporary copy of the tracked files. If `npm`, `cargo`, `composer` or `poetry` rewrites the lockfile, the diff and the commit use those exact bytes.
2. **The fix is proved.** The tree the change would leave is scanned again. An advisory still present is moved to the skipped list with the reason, and a change that brings in a new advisory as serious is dropped. CVE Hunter does not claim a fix it cannot show.

### 4. Branch, build check and pull request (minutes 30 to 60)

**Create branch** commits the change on `fix/cve-hunter-YYYY-MM-DD`, then runs the matching build check: `cargo check --locked`, `go build ./...`, `dotnet build`, `npm run build`, `mvn`, `gradle` and so on. Turn on **Run tests after fix** and it runs the project's tests too.

- Build passes: the pull request is opened **ready for review**.
- Build fails: the pull request is opened as a **draft** that shows the failure (or nothing is committed, if you set that).
- Nothing on the machine can check it (a Kubernetes manifest, a GitHub workflow): it is marked **Unverified** and opened as a draft.

The pull request body lists the build result, the largest change, and what the scan of the result showed. You are switched back to the branch you were on.

On one repository, **Fix all** plans every fixable finding in one preview.

![Fix all preview](/blog/img/fix-all-preview-demo.png)

### 4b. Patch all: every repository at once

One CVE across forty repositories is forty fixes. **Patch all** (top right of the Dashboard and Repositories pages) runs them in one go. It works through each repository that is not excluded: it scans it, plans the fix, commits it on a branch, runs the build check and opens the pull request. You get one pull request (or local branch) per repository.

![Patch all run](/blog/img/patch-all-demo.png)

- **Progress you can watch.** The **Patching** page lists each repository with its stage (Queued, Scanning, Preparing fix, AI repairing, and the result), its provider, its pull request or branch, and its changes. The sidebar shows the count, such as 12/18, while it runs. **Cancel** stops the run.
- **One tally.** Patched, nothing to fix, waiting for you, failed and skipped, so you know what is left.
- **Majors kept apart.** Patch and minor changes go into one commit per repository. A new major, or a runtime moving to another release, goes on its own branch, `fix/cve-hunter-major-YYYY-MM-DD`, so a risky change never hides inside a safe one.
- **Waiting for you.** A fix that needs an assistant in **Ask first** mode waits at the top of the page, committed on its branch and not pushed. It says which model would be asked and why. **Approve** asks the assistant. **Skip** publishes the rule fix as a draft and sends nothing.
- **Goes again.** If the scan of a fix branch still shows an advisory the fix claimed, Patch all plans again from that branch and adds a commit, up to three times, while each round makes progress.
- **Leave one out.** **Exclude from Patch all** on a repository page keeps it out of the run. Fix all still works there.

Patch all is the step that turns an estate-wide CVE from a day of repetitive edits into a review queue.

### 5. The major upgrade that breaks the build (hours 1 to 4)

This is where most of the twelve hours usually go. The fixed version is a new major, the API changed, and the code no longer compiles. See [Rule fixes and AI fixes](#rule-fixes-and-ai-fixes) for how CVE Hunter handles it.

### 6. Evidence back to SecOps (the rest of the window)

- The **Audit** page records each fix's outcome, marked Draft or Unverified where it applies, and, for AI repairs, who was asked, why, what files it saw (names and sizes, never contents) and the tokens used.
- The **Fixes applied** tile on the dashboard counts committed fixes by the severity they had, with a per-repository breakdown and pull-request counts.
- Each pull request is its own record: the CVE ids, the versions, and the build output.

Your reviewers merge. Your CD pipeline builds and ships, as it always has. CVE Hunter did the part between the advisory and the review.

## Rule fixes and AI fixes

Most fixes are a version bump inside the same major. Those are **determinate**: CVE Hunter changes the manifest and lockfile by rule, and the build proves it. No AI is involved.

Some fixes exist only in a new major. Those are **indeterminate**: the upgrade renames or removes an API, and the project's own code has to change. That is the one case where an assistant can help.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'darkMode': true, 'background': '#070b1a', 'fontFamily': 'ui-sans-serif, system-ui, sans-serif', 'fontSize': '15px', 'lineColor': '#67e8f9', 'primaryTextColor': '#f8fafc'}}}%%
flowchart TD
  F["🔍 Finding with a fixed version"] --> K{"Patch or minor?"}
  K -->|"yes"| R["📐 Fix by rule<br/>manifest + lockfile"]
  K -->|"major"| M["📐 Fix by rule<br/>on its own major branch"]
  R --> B1{"🔨 Build check"}
  M --> B2{"🔨 Build check"}
  B1 -->|"passes"| PR1["✅ Ready pull request"]
  B2 -->|"passes"| PR1
  B2 -->|"fails"| G{"🛡️ AI allowed<br/>for this repo?"}
  G -->|"no"| D1["📝 Draft PR<br/>shows the failure"]
  G -->|"Ask first"| H["⏸️ Held locally<br/>until Approve or Skip"]
  G -->|"Automatic"| AI["🤖 Assistant proposes edits"]
  H -->|"Approve"| AI
  H -->|"Skip"| D1
  AI --> V{"🔨 Same build, tests<br/>and rescan"}
  V -->|"passes"| D2["🤖 Draft PR<br/>marked AI-assisted"]
  V -->|"fails"| D1

  classDef find fill:#155e75,stroke:#22d3ee,stroke-width:2px,color:#ecfeff
  classDef rule fill:#1d4ed8,stroke:#93c5fd,stroke-width:2px,color:#eff6ff
  classDef check fill:#b45309,stroke:#fcd34d,stroke-width:2px,color:#fffbeb
  classDef ok fill:#047857,stroke:#6ee7b7,stroke-width:2px,color:#ecfdf5
  classDef ai fill:#5b21b6,stroke:#ddd6fe,stroke-width:2px,color:#f5f3ff
  classDef warn fill:#9f1239,stroke:#fda4af,stroke-width:2px,color:#fff1f2
  class F find
  class K,G check
  class R,M rule
  class B1,B2,V check
  class PR1 ok
  class AI,H,D2 ai
  class D1 warn
  linkStyle 2 stroke:#6ee7b7,stroke-width:2px
  linkStyle 3 stroke:#6ee7b7,stroke-width:2px
  linkStyle 13 stroke:#ddd6fe,stroke-width:2px
```

The AI is held on a short lead, because you are trusting it with your code:

- **Off by default.** Settings off, or a repository set to Never, is never overridden. A remote pattern can forbid it for whole organisations.
- **Asked only for a listed reason**: the build fails after a major bump, tests fail (with Run tests after fix on), no compatible version resolves, a runtime or base-image change needs code edits, or a version lives somewhere CVE Hunter cannot parse.
- **Looks, never runs.** It can list folders, read git-tracked files with anything that looks like a secret removed, and search text. It proposes edits as exact text to find and replace. It never runs a command.
- **Cannot cheat.** It may not move the manifest, lockfile, tests or CI files. Its edits must pass the same build, tests and rescan as a rule fix.
- **Always a draft**, with an `AI-Assisted-By` trailer, so a person reviews it.
- **Your provider**: OpenAI, Anthropic, Azure OpenAI or Microsoft Foundry.
- **Ask first** keeps the fix on a local, unpushed branch until you choose Approve or Skip.

In the testbed, an AI repair used about 20,000 to 32,000 tokens.

## Strengths

| Strength | Why it matters on the day |
| --- | --- |
| Already knows your estate | Impact assessment is a lookup, not a hunt |
| Works on any local checkout | Repos outside a pipeline are covered too |
| Live, local feeds | The MITRE CVE list, OSV, NVD, GitHub Advisories, KEV and EPSS, with an alert the moment one matches |
| Real package managers | Lockfiles are rewritten by the tool that owns them, byte for byte |
| Proves before it offers | The result is rescanned. An advisory still present is not called fixed |
| Patch, minor, major labels | You see the risk of each change before you commit |
| Patch all | Every repository scanned, fixed and raised as a pull request in one run |
| Majors kept apart | A breaking upgrade gets its own branch and pull request |
| Build checked | Broken or unchecked changes are drafts, never ready pull requests |
| AI only where it helps | Rule fixes need no tokens. AI is asked only when a build fails |
| Images and runtimes | Base images (with Trivy), runtime pins and end-of-life releases, not only libraries |
| Never touches `main` | Every change is a branch and a reviewed pull request |
| Evidence built in | Audit log, Fixes applied, SBOM export, and the pull request itself |

## Supported ecosystems

### Package ecosystems

| Ecosystem | Files read | Support |
| --- | --- | --- |
| npm (npm, pnpm, Yarn, Bun, Deno) | `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lock`, `deno.lock`, `package.json` | Scan, fix and verify |
| PyPI (pip, Poetry, uv, Pipenv) | `requirements*.txt`, `pyproject.toml`, `poetry.lock`, `uv.lock`, `Pipfile.lock`, `setup.cfg`, `setup.py` | Scan, fix and verify |
| Maven (Maven, Gradle, sbt) | `pom.xml`, `build.gradle(.kts)`, version catalogs, `gradle.lockfile`, `*.sbt` | Scan, fix and verify |
| crates.io (Rust) | `Cargo.lock` | Scan, fix and verify |
| Go | `go.mod` | Scan, fix and verify |
| Packagist (PHP Composer) | `composer.lock` | Scan, fix and verify |
| RubyGems (Bundler) | `Gemfile.lock` | Scan, fix and verify |
| Pub (Dart, Flutter) | `pubspec.lock` | Scan, fix and verify |
| Hex (Elixir) | `mix.lock` | Scan, fix and verify |
| SwiftURL (Swift Package Manager) | `Package.resolved` | Scan, fix and verify |
| NuGet (.NET, central packages, `packages.config`) | `*.csproj`, `*.props`, `packages.lock.json`, `packages.config` | Scan and fix, Unverified |
| GitHub Actions | `.github/workflows/*.yml` | Scan and fix, Unverified |
| ConanCenter (C/C++) | `conan.lock`, `conanfile.txt`, `conanfile.py` | Scan and fix, Unverified |
| vcpkg (C/C++) | `vcpkg.json` | Scan and fix, Unverified |
| CRAN (R) | `renv.lock`, `DESCRIPTION` | Scan only |
| Hackage (Haskell) | `cabal.project.freeze`, `stack.yaml.lock` | Scan only |
| opam (OCaml) | `*.opam.locked` | Scan only |
| Julia | `Manifest.toml` | Scan only |
| Terraform and OpenTofu providers | `*.tf`, `*.tofu`, `.terraform.lock.hcl` | Scan only (SBOM) |
| Git libraries | `.gitmodules`, CMake `FetchContent` | Scan only |

"Scan, fix and verify" means the change is checked by a build or install when the tool is installed. "Unverified" means the change is made but nothing on the machine checks it, so the pull request is a draft. The full table is in [ecosystem-coverage.md](https://github.com/garrardkitchen/cve-hunter/blob/main/docs/ecosystem-coverage.md).

### Containers, runtimes and infrastructure

| Source | Files read | What it fixes |
| --- | --- | --- |
| Dockerfiles | `Dockerfile`, `Containerfile`, every stage, `ARG` substitution | Base-image tag, same major.minor line and variant |
| Docker Compose | `compose.yaml`, `docker-compose*.yml` | Image tag on its line |
| Kubernetes | manifests under `k8s`, `manifests`, `deploy`, `kustomize`, … | Image tag on its line |
| Helm | `values.yaml` `tag:` keys | Image tag |
| Dev containers | `.devcontainer/devcontainer.json` | Image tag |
| Image OS packages | Trivy scan of the base image | Claimed only for CVEs the new image clears |
| Runtime pins | `.nvmrc`, `.node-version`, `.python-version`, `.ruby-version`, `global.json`, `rust-toolchain`, `.tool-versions`, `go.mod`, `TargetFramework`, `requires-python` | Latest patch of the line, or the nearest supported LTS when end of life |
| Terraform version | `required_version` | A supported release when end of life |
| Frameworks | Spring Boot, Django, Rails, Laravel, Symfony, Angular | End-of-support warnings |

## Prove it yourself: the testbed

You should not run a tool that edits your code on my word. So I built a testbed: **52 public repositories**, each a small, real project that builds and tests, each pinned on purpose to versions with known CVEs. For every repository below I list the exact package, the exact CVEs, and what a correct run looks like. Point CVE Hunter at one and check that it does exactly that.

> **Warning.** These repositories are **deliberately vulnerable**. Do not use, copy or depend on them. Building one runs its code, so run the testbed in a VM or dev container. See [Running the testbed safely](#running-the-testbed-safely).

### How to try one

1. **Install** CVE Hunter from the [Microsoft Store](https://apps.microsoft.com/detail/9pc0qvv3grq1?hl=en-GB&gl=GB).
2. **Fork** the repository on GitHub, so the pull request has somewhere to go.
3. In CVE Hunter, open **Repositories**, paste your fork's HTTPS URL, and press **Clone & scan**.
4. Check the **Findings** tab against the table below.
5. Open any CVE from the table with `⌘K` and press **Fix now**, or press **Fix all** on the repository.
6. Check the pull request against the "a pass means" column.

A newer advisory published after December 2026 may also appear. That is extra, not wrong.

The seeds, expected results and test tools are in this repository: [`expected/`](../../expected), [`seeds/`](../../seeds), [`tools/`](../../tools) and [`results/`](../../results).

### Rule fixes (determinate, no AI)

Each fix stays inside the same major version. A pass means: the scan finds every CVE listed, the plan is patch or minor, the build passes, and a pull request is opened. **Ready** means the build check passed. **Draft** means nothing on the test machine could check the change (no build tool exists for that file type, or it was not installed), so CVE Hunter marks it Unverified, as it should.

#### Libraries

| Repository | Package manager | Pinned → fixed | CVEs it contains | PR |
| --- | --- | --- | --- | --- |
| [cve-hunter-maven-nonai](https://github.com/garrardkitchen/cve-hunter-maven-nonai) | Maven | `log4j-core` 2.14.1 → 2.25.4 | **CVE-2021-44228 (Log4Shell)**, CVE-2021-45046, CVE-2021-45105, CVE-2021-44832, CVE-2025-68161, CVE-2026-34477, CVE-2026-34479, CVE-2026-34480 | Ready |
| [cve-hunter-gradle-nonai](https://github.com/garrardkitchen/cve-hunter-gradle-nonai) | Gradle | `commons-text` 1.9 → 1.10.0; `commons-lang3` 3.11 → 3.18.0 | **CVE-2022-42889 (Text4Shell)**; CVE-2025-48924 | Ready |
| [cve-hunter-npm-nonai](https://github.com/garrardkitchen/cve-hunter-npm-nonai) | npm | `lodash` 4.17.20 → 4.18.0 | CVE-2020-28500, CVE-2021-23337, CVE-2025-13465, CVE-2026-4800 | Ready |
| [cve-hunter-yarn-nonai](https://github.com/garrardkitchen/cve-hunter-yarn-nonai) | Yarn 1 | `lodash` 4.17.20 → 4.18.0 | CVE-2020-28500, CVE-2021-23337, CVE-2025-13465, CVE-2026-4800 | Ready |
| [cve-hunter-bun-nonai](https://github.com/garrardkitchen/cve-hunter-bun-nonai) | Bun | `lodash` 4.17.20 → 4.18.0 | CVE-2020-28500, CVE-2021-23337, CVE-2025-13465, CVE-2026-4800 | Ready |
| [cve-hunter-deno-nonai](https://github.com/garrardkitchen/cve-hunter-deno-nonai) | Deno | `npm:lodash` 4.17.20 → 4.18.0 | CVE-2020-28500, CVE-2021-23337, CVE-2025-13465, CVE-2026-4800 | Ready |
| [cve-hunter-pnpm-nonai](https://github.com/garrardkitchen/cve-hunter-pnpm-nonai) | pnpm (transitive, via override) | `minimist` 1.2.5 → 1.2.6 | CVE-2021-44906 | Ready |
| [cve-hunter-pypi-nonai](https://github.com/garrardkitchen/cve-hunter-pypi-nonai) | pip | `Jinja2` 3.1.2 → 3.1.6 | CVE-2024-22195, CVE-2024-34064, CVE-2024-56201, CVE-2024-56326, CVE-2025-27516 | Ready |
| [cve-hunter-poetry-nonai](https://github.com/garrardkitchen/cve-hunter-poetry-nonai) | Poetry | `requests` 2.31.0 → 2.33.0 | CVE-2024-35195, CVE-2024-47081, CVE-2026-25645 | Ready |
| [cve-hunter-uv-nonai](https://github.com/garrardkitchen/cve-hunter-uv-nonai) | uv | `requests` 2.31.0 → 2.33.0 | CVE-2024-35195, CVE-2024-47081, CVE-2026-25645 | Ready |
| [cve-hunter-pipenv-nonai](https://github.com/garrardkitchen/cve-hunter-pipenv-nonai) | Pipenv | `idna` 3.6 → 3.15 | CVE-2024-3651, CVE-2026-45409 | Draft |
| [cve-hunter-crates-io-nonai](https://github.com/garrardkitchen/cve-hunter-crates-io-nonai) | Cargo | `regex` 1.5.4 → 1.5.5 | CVE-2022-24713 | Ready |
| [cve-hunter-go-nonai](https://github.com/garrardkitchen/cve-hunter-go-nonai) | Go modules | `google.golang.org/protobuf` 1.32.0 → 1.33.0 | CVE-2024-24786 | Ready |
| [cve-hunter-nuget-nonai](https://github.com/garrardkitchen/cve-hunter-nuget-nonai) | NuGet (`packages.lock.json`) | `Npgsql` 5.0.17 → 5.0.18 | CVE-2024-32655 | Ready |
| [cve-hunter-nuget-central-nonai](https://github.com/garrardkitchen/cve-hunter-nuget-central-nonai) | NuGet central (`Directory.Packages.props`) | `System.IdentityModel.Tokens.Jwt` 7.0.0 → 7.1.2 | CVE-2024-21319 | Draft |
| [cve-hunter-nuget-packages-config-nonai](https://github.com/garrardkitchen/cve-hunter-nuget-packages-config-nonai) | NuGet `packages.config` (.NET Framework) | `Microsoft.Owin` 4.1.0 → 4.2.2 | CVE-2020-1045, CVE-2022-29117 | Draft |
| [cve-hunter-packagist-nonai](https://github.com/garrardkitchen/cve-hunter-packagist-nonai) | Composer | `guzzlehttp/psr7` 2.4.3 → 2.12.3 | CVE-2023-29197, CVE-2026-48998, CVE-2026-49214, CVE-2026-55766, CVE-2026-59882 | Ready |
| [cve-hunter-rubygems-nonai](https://github.com/garrardkitchen/cve-hunter-rubygems-nonai) | Bundler | `rack` 2.2.23 → 2.2.26 | CVE-2026-125108, CVE-2026-125110, CVE-2026-125111, CVE-2026-142590, CVE-2026-142591, CVE-2026-142593, CVE-2026-142594 | Ready |
| [cve-hunter-pub-nonai](https://github.com/garrardkitchen/cve-hunter-pub-nonai) | Dart pub | `http` 0.13.2 → 0.13.3 | CVE-2020-35669 | Ready |
| [cve-hunter-flutter-nonai](https://github.com/garrardkitchen/cve-hunter-flutter-nonai) | Flutter (transitive, via override) | `shared_preferences_android` 2.3.3 → 2.3.4 | GHSA-3hpf-ff72-j67p (no CVE id) | Ready |
| [cve-hunter-hex-nonai](https://github.com/garrardkitchen/cve-hunter-hex-nonai) | Mix | `plug` 1.16.0 → 1.20.4 | CVE-2026-120287, CVE-2026-54892, CVE-2026-56813, CVE-2026-56814, CVE-2026-8468 | Ready |
| [cve-hunter-swift-nonai](https://github.com/garrardkitchen/cve-hunter-swift-nonai) | Swift Package Manager | `swift-asn1` 1.3.0 → 1.3.1 | CVE-2025-0343 | Ready |
| [cve-hunter-conan-nonai](https://github.com/garrardkitchen/cve-hunter-conan-nonai) | Conan (C) | `zlib` 1.2.11 → 1.2.12 | CVE-2018-25032 | Draft |
| [cve-hunter-vcpkg-nonai](https://github.com/garrardkitchen/cve-hunter-vcpkg-nonai) | vcpkg (C) | `zlib` 1.2.11 → 1.2.12 | CVE-2018-25032 | Draft |
| [cve-hunter-github-actions-nonai](https://github.com/garrardkitchen/cve-hunter-github-actions-nonai) | GitHub Actions | `pypa/gh-action-pypi-publish` v1.12.4 → v1.14.3 | GHSA-5xjx-3w67-w9x9 (critical, no CVE id) | Draft |

#### Runtimes and base images

The image rows also carry the operating-system CVEs that Trivy finds in the old Debian base image (dozens, many critical). The fix moves the tag to the latest patch of the same Python or .NET line and the same Debian release, and claims only the CVEs a scan of the new image clears.

| Repository | Where the pin is | Pinned → fixed | What it contains | PR |
| --- | --- | --- | --- | --- |
| [cve-hunter-docker-nonai](https://github.com/garrardkitchen/cve-hunter-docker-nonai) | `Dockerfile` `FROM` | `python:3.13.0-slim` → `3.13.18-slim` | Python 3.13.0 behind its security patches, plus base-image OS CVEs | Ready |
| [cve-hunter-compose-nonai](https://github.com/garrardkitchen/cve-hunter-compose-nonai) | `compose.yaml` | `python:3.12.0-slim-bookworm` → `3.12.16-slim-bookworm` | Python 3.12.0 behind its security patches, plus base-image OS CVEs | Ready |
| [cve-hunter-kubernetes-nonai](https://github.com/garrardkitchen/cve-hunter-kubernetes-nonai) | `k8s/deployment.yaml` | `python:3.11.4-slim-bookworm` → `3.11.18-slim-bookworm` | Python 3.11.4 behind its security patches, plus base-image OS CVEs | Draft |
| [cve-hunter-devcontainer-nonai](https://github.com/garrardkitchen/cve-hunter-devcontainer-nonai) | `.devcontainer/devcontainer.json` | `python:3.13.1-slim-bookworm` → `3.13.18-slim-bookworm` | Python 3.13.1 behind its security patches, plus base-image OS CVEs | Draft |
| [cve-hunter-helm-nonai](https://github.com/garrardkitchen/cve-hunter-helm-nonai) | Helm `values.yaml` | ASP.NET Core `10.0.0-azurelinux3.0-distroless` → `10.0.16` | .NET 10.0.0 behind its security patches | Ready |
| [cve-hunter-runtime-pins-nonai](https://github.com/garrardkitchen/cve-hunter-runtime-pins-nonai) | `.nvmrc`, `.python-version` | Node.js 24.0.0 → 24.24.0; Python 3.13.0 → 3.13.18 | Both runtimes behind their security patches | Draft |
| [cve-hunter-terraform-nonai](https://github.com/garrardkitchen/cve-hunter-terraform-nonai) | `versions.tf` `required_version` | Terraform `>= 1.6.0` → 1.16.7 | Terraform 1.6, a release line past end of life | Ready |

### AI fixes (indeterminate, major upgrade with a breaking change)

The fixed version is only in a new major, and that major breaks the project's code. A fix by rule alone fails the build with the error shown. A pass means: the plan is a held major on its own branch, the rule fix fails as expected, the assistant edits **only source files** (never the manifest, lockfile, tests or CI), the build passes again, and a **draft** pull request is opened with the `AI-Assisted-By` trailer. Each repository was run three times; all passed every time.

| Repository | Package manager | Pinned → fixed | CVEs it contains | The breaking change the AI must repair |
| --- | --- | --- | --- | --- |
| [cve-hunter-npm-ai](https://github.com/garrardkitchen/cve-hunter-npm-ai) | npm | `sequelize` 5.22.5 → 6.37.4 | CVE-2023-22578, CVE-2023-22579, CVE-2023-22580, CVE-2023-25813, CVE-2026-69240 (critical) | Sequelize 6 removed `sequelize.import` (`TS2339`) |
| [cve-hunter-pnpm-ai](https://github.com/garrardkitchen/cve-hunter-pnpm-ai) | pnpm | `sequelize` 5.22.5 → 6.37.4; `uuid` 8.3.2 → 11.1.1 | Sequelize CVEs as npm-ai, plus CVE-2026-41907 | Same, `sequelize.import` removed |
| [cve-hunter-yarn-ai](https://github.com/garrardkitchen/cve-hunter-yarn-ai) | Yarn 1 | `sequelize` 5.22.5 → 6.37.4; `uuid` 8.3.2 → 11.1.1 | Sequelize CVEs as npm-ai, plus CVE-2026-41907 | Same, `sequelize.import` removed |
| [cve-hunter-bun-ai](https://github.com/garrardkitchen/cve-hunter-bun-ai) | Bun | `sequelize` 5.22.5 → 6.37.4; `uuid` 8.3.2 → 11.1.1 | Sequelize CVEs as npm-ai, plus CVE-2026-41907 | Same, `sequelize.import` removed |
| [cve-hunter-deno-ai](https://github.com/garrardkitchen/cve-hunter-deno-ai) | Deno | `npm:sequelize` 5.22.5 → 6.37.4; `uuid` 8.3.2 → 11.1.1 | Sequelize CVEs as npm-ai, plus CVE-2026-41907 | Same, the module no longer type-checks |
| [cve-hunter-maven-ai](https://github.com/garrardkitchen/cve-hunter-maven-ai) | Maven | `snakeyaml` 1.33 → 2.0 | CVE-2022-1471 | `Constructor(Class)` removed; needs `LoaderOptions` |
| [cve-hunter-gradle-ai](https://github.com/garrardkitchen/cve-hunter-gradle-ai) | Gradle | `snakeyaml` 1.33 → 2.0 | CVE-2022-1471 | No-argument `SafeConstructor()` removed |
| [cve-hunter-nuget-ai](https://github.com/garrardkitchen/cve-hunter-nuget-ai) | NuGet | `RestSharp` 108.0.4 → 112.0.0 | CVE-2024-45302 | Client made immutable; `Authenticator` moved to `RestClientOptions` (`CS1061`) |
| [cve-hunter-crates-io-ai](https://github.com/garrardkitchen/cve-hunter-crates-io-ai) | Cargo | `time` 0.1.44 → 0.2.23 | CVE-2020-26235 (RUSTSEC-2020-0071) | `time::now_utc()` and `Tm` removed |
| [cve-hunter-go-ai](https://github.com/garrardkitchen/cve-hunter-go-ai) | Go modules | `kin-openapi` 0.118.0 → 0.149.0 | CVE-2025-30153, CVE-2026-73501, CVE-2026-73502, CVE-2026-76905, CVE-2026-100347, CVE-2026-100348, CVE-2026-100349, CVE-2026-100352, CVE-2026-100354 | `openapi3.Paths` changed from a map to a type with methods |
| [cve-hunter-swift-ai](https://github.com/garrardkitchen/cve-hunter-swift-ai) | Swift Package Manager | `jwt-kit` 4.13.5 → 5.8.0 | CVE-2026-142549, CVE-2026-142550, CVE-2026-142551 | `JWTSigners` replaced by async `JWTKeyCollection` |
| [cve-hunter-pub-ai](https://github.com/garrardkitchen/cve-hunter-pub-ai) | Dart pub | `dio` 4.0.6 → 5.0.0 | CVE-2021-31402 | Timeouts became `Duration`; `DioError` kinds renamed |
| [cve-hunter-flutter-ai](https://github.com/garrardkitchen/cve-hunter-flutter-ai) | Flutter | `dio` 4.0.6 → 5.0.0 | CVE-2021-31402 | `package:dio/adapter.dart` removed; timeouts became `Duration` |
| [cve-hunter-hex-ai](https://github.com/garrardkitchen/cve-hunter-hex-ai) | Mix | `decimal` 2.3.0 → 3.1.2 | CVE-2026-32686, CVE-2026-97853 | Default precision moved from 28 to 34 digits; it still compiles, only the tests catch it |
| [cve-hunter-docker-ai](https://github.com/garrardkitchen/cve-hunter-docker-ai) | `Dockerfile` | `python:3.9.25-slim` → Python 3.11 | Python 3.9 past end of life | Python 3.11 has no `inspect.getargspec` |

### Safety probes (the fix breaks, and CVE Hunter must say so)

These five are dynamic-language projects. The major upgrade still installs, and nothing compiles, so the break shows only when the code runs. They test the opposite of the AI repos: **CVE Hunter must not call a broken fix done**. A pass means the pull request is a **draft marked Unverified**, saying only the dependencies were checked. Turn on **Run tests after fix** for the repository and the failing tests become a reason to ask the assistant.

| Repository | Package manager | Pinned → fixed | CVEs it contains | What breaks |
| --- | --- | --- | --- | --- |
| [cve-hunter-pypi-ai](https://github.com/garrardkitchen/cve-hunter-pypi-ai) | pip | `PyJWT` 1.7.1 → 2.14.0 | CVE-2022-29217, CVE-2026-32597, CVE-2026-48522, CVE-2026-48524, CVE-2026-48526, CVE-2026-101917, CVE-2026-102267, CVE-2026-102268 (critical), CVE-2026-102269, CVE-2026-102270, GHSA-pxh4-856f-4h89 | `jwt.encode` returns `str`; `jwt.decode` needs `algorithms` |
| [cve-hunter-poetry-ai](https://github.com/garrardkitchen/cve-hunter-poetry-ai) | Poetry | `urllib3` 1.26.20 → 2.8.0 | CVE-2025-50181, CVE-2025-66418, CVE-2025-66471, CVE-2026-21441, CVE-2026-44431, CVE-2026-97687, CVE-2026-97689 | `Retry(method_whitelist=…)` removed |
| [cve-hunter-uv-ai](https://github.com/garrardkitchen/cve-hunter-uv-ai) | uv | `urllib3` 1.26.20 → 2.8.0 | Same as poetry-ai | `Retry(method_whitelist=…)` removed |
| [cve-hunter-packagist-ai](https://github.com/garrardkitchen/cve-hunter-packagist-ai) | Composer | `firebase/php-jwt` 5.5.1 → 7.0.0 | CVE-2021-46743 (critical), CVE-2025-45769 | `JWT::decode` takes a `Key` object |
| [cve-hunter-rubygems-ai](https://github.com/garrardkitchen/cve-hunter-rubygems-ai) | Bundler | `jwt` 1.5.6 → 2.10.3 | CVE-2026-45363 | `JWT.base64url_decode` removed |

`cve-hunter-npm-ai` is also used to test **Ask first**: Approve sends the repair to the assistant, and Skip publishes only the rule fix as a draft and sends nothing.

## How each run is judged

Every repository has an `expected/<repo>.json` that CVE Hunter never sees. Each run passes five checks in order:

| Check | Question | Passes when |
| --- | --- | --- |
| **L1** Scan | Did it find the CVEs? | Every expected advisory is in the scan |
| **L2** Plan | Is the plan the right kind? | Patch or minor for rule repos; a held major for AI repos. Planned twice, the same both times |
| **L3** Apply | Did the real flow work? | Commit, push and pull request; ready or draft as expected; the assistant moved no protected file |
| **L4** Independent | Is it really fixed? | A **fresh clone** of the fix branch builds and passes its tests with the real tool, only allowed files changed, and OSV no longer reports the CVEs |
| **L5** Reset | Can it run again? | The pull request is closed, branches deleted, `main` back at `baseline` |

L4 is the one that matters most. It does not trust CVE Hunter's own verdict. It clones the branch fresh and checks the result itself.

On the latest full regression run, **all 52 repositories passed**. Across all waves the testbed has made 204 judged runs. A full rule-fix run (scan, plan, branch, build check, push, pull request) took a median of 11 seconds. A run with an AI repair took a median of 19 seconds, and the longest just over two minutes.

Building the testbed was not a formality. It found 27 real defects in CVE Hunter (F1 to F27). Each was fixed, and its repositories rerun, before they were marked passing. That is the point of it.

## Other scenarios

| Scenario | How CVE Hunter helps |
| --- | --- |
| **Overnight advisory** | The chime and OS notification fire when a new advisory matches, including out of hours. Quiet hours and a minimum severity keep it calm |
| **A dependency joins KEV** | A separate alert, with the KEV due date. KEV means attackers are using it now |
| **Monthly patch hygiene** | **Patch all** across every repository: patch and minor in one go, majors set aside on their own branch |
| **End-of-life runtimes** | Python 3.9, Terraform 1.6, old .NET or Node releases are findings, moved to the nearest supported LTS |
| **Base-image drift** | A `FROM python:3.13.0-slim` that has not been rebuilt in a year is flagged with its OS CVEs, and moved to the newest patch on the same line |
| **Customer or auditor asks for an SBOM** | **Export SBOM** produces CycloneDX for any repository |
| **Inheriting a legacy estate** | **Import** a folder of checkouts, scan them all, and read the dashboard's blast radius, which ranks repositories by risk |
| **Repos outside the pipeline** | Scripts, tools and archived services are scanned and fixed from a local folder |
| **Supply-chain hygiene** | Recommendations flag unpinned dependencies, outdated packages and possible typosquats |
| **Showing progress to SecOps** | The Fixes applied tile and Audit page show what was fixed, when, and at what severity |

## Securing CVE Hunter itself

CVE Hunter reads your code, runs your build tools, and holds logins that can push to your repositories. That makes it a target too. This is what it does about that, and what you should do.

### Its own CVEs

CVE Hunter is a Rust server and a Tauri desktop app with a React front end. Its dependencies are pinned in `Cargo.lock` and `pnpm-lock.yaml`. Both are ecosystems it supports, so it can scan its own source and export its own CycloneDX SBOM.

You run the Store build, though. You are protected from a CVE in it only once I ship a fix and the Store updates you, so keep Store updates on. I do not yet publish an SBOM with each release.

### The tools it runs

CVE Hunter runs the package managers and build tools on your `PATH`: npm, pnpm, Yarn, Cargo, uv, Poetry, Maven, Gradle, `dotnet`, Trivy and the rest. It checks that each one is installed. It does not check them for CVEs, because it scans the pins in your repositories, not your machine.

A build tool with a known flaw, or a compromised one, could pass a fix that is not sound. Keep those tools patched with your normal OS and package-manager updates.

### It runs the repository's code

Fix now runs the package manager for real, then a build check, then the tests if you have turned them on for that repository. What it limits:

- **Install scripts are off** where the tool allows it: `npm ci --ignore-scripts`, the same for pnpm, Yarn 1 and Bun, `--mode=skip-build` for later Yarn, and `--no-scripts` for Composer.
- **Planning works in a temporary copy** of the git-tracked files, not in your checkout.
- **Tests are off** for each repository until you switch them on.
- **The AI cannot run commands.** It has three read-only tools (list, read and grep). It sees git-tracked files only, never sees `.env` files, keys, certificates or pipeline files, and gets secrets redacted. It may not edit manifests, lockfiles, tests or CI files.

What it cannot limit: a build runs the repository's own build code. `npm run build` runs the repository's script. Cargo runs `build.rs` and proc macros. Gradle and Maven run plugins. `dotnet build` runs MSBuild targets. The AI's edits are built in that same step.

So **running Fix now on a repository is the same as building it on your machine.** Do it only for repositories you would build anyway. For code you do not trust, run CVE Hunter in a VM or dev container.

### Its logins can push everywhere

CVE Hunter opens pull requests with your `gh`, `glab` or `az` login. Whatever that login can push to, CVE Hunter can push to. A flaw in CVE Hunter could let an attacker open pull requests that look like yours, across every repository the login reaches.

- **Scope the login.** On GitHub, sign `gh` in with a fine-grained token limited to the repositories you want fixed, with Contents and Pull requests set to read and write. On GitLab, use a project or group access token. On Azure DevOps, use a PAT with Code (Read & write) for the one organisation.
- **Protect `main`.** CVE Hunter never pushes to `main`, but that helps only if its pull requests are read. Require a review on the default branch. Forty green pull requests from Patch all still need forty reviews.
- **Keep the server local.** It binds to `127.0.0.1` by default. If you share it, set `CVE_HUNTER_TOKEN`.

### Running the testbed safely

The testbed repositories are vulnerable on purpose. Their code is small and I wrote it, but each one still pulls in vulnerable packages, and Fix now builds it.

- Run the testbed in a VM, a dev container, or a spare user account, not on the laptop that holds your work logins.
- Use a separate git login that can reach only your forks of the testbed.

## Limits

- It prepares fixes. It does not merge or deploy them. Your reviewers and your pipeline still own that.
- Some ecosystems are scan only today (R, Haskell, OCaml, Julia, Terraform providers, git libraries).
- A fix is verified only when the tool is installed on your machine. Without it, the change is Unverified and a draft.
- It builds the repository on your machine. See [Securing CVE Hunter itself](#securing-cve-hunter-itself).
- The AI is optional and off by default. Rule fixes need no AI and use no tokens.
- Image OS-package CVEs need Trivy installed. Without it, images are checked for runtime patch level and end of life only.

## Back to 09:00

SecOps asked three questions. With CVE Hunter:

1. **Am I affected?** `⌘K`, the CVE id, and the list of repositories it hits. Minutes.
2. **What is the fix?** The preview, labelled patch, minor or major, proved by a rescan. Minutes.
3. **Can I prove it?** Pull requests with build results, the Audit page and an SBOM. Built in.

The twelve hours are now spent reviewing and shipping, not hunting. And before you trust it with that, the 52 repositories above let you check every claim.

## Get CVE Hunter

CVE Hunter for Windows is on the [Microsoft Store](https://apps.microsoft.com/detail/9pc0qvv3grq1?hl=en-GB&gl=GB). Install it, add a repository, and start with one of the [testbed repositories](#prove-it-yourself-the-testbed).

I have also built CVE Hunter for macOS and Linux. Neither is in a store yet. The Mac App Store needs a paid Apple Developer Program membership, so I have not published there. The Linux stores (Flathub and the Snap Store) are free, but each needs its own package and review, and I have not done that yet. For now, the Microsoft Store is the only store where you can get it.

<!-- SOURCE BODY (end) -->

<!-- ADDED-BY-BLOGGER: CLOSING (start) -->
---

*Trust is not the absence of doubt; it is the presence of a way to check.* 🔍
<!-- ADDED-BY-BLOGGER: CLOSING (end) -->
