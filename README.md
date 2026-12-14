<p align="center">
  <img src="assets/icon.png" alt="Beautiful Qt: a green Q on a dark field" width="160">
</p>

# Beautiful Qt

Three standard [Agent Skills](https://agentskills.io) and a lints config that
teach coding agents to write, review, port, and enforce idiomatic
**Qt 6 desktop applications in C++20**:

- **`qt-best-practices`** loads whenever an agent writes or changes a Qt app,
  and steers it toward a sacred GUI thread, a widget-free core and a
  low-end performance budget.
- **`qt-review`** reviews existing code — a Widgets/QML screen, ViewModel,
  model, thread boundary, SDK/SQLite adapter, or diff — and writes a
  prioritized report where every finding cites the rule it breaks and shows
  the fix.
- **`qt-port`** ports Qt 5, QML-only, PySide/PyQt, Electron, or a web screen
  to Qt 6 C++ with the same behavior, porting the original tests first.
- **`lints/`** is a drop-in clang-tidy + clang-format unit that runs in CI.

They work with Claude Code, OpenAI Codex, GitHub Copilot, Cursor, Gemini CLI,
and any other agent that reads the Agent Skills format.

### Changelog

Every change to this repository is recorded in [CHANGELOG.md](CHANGELOG.md) — Keep a Changelog format, dated entries, newest first (see CLAUDE.md for the convention). Latest, in one line: the client agent plane adds `design-critique-reviewer`, a Facta-Dev customization of the ei2 `specialist-design` design methodology that critiques a Qt screen against the pack's tokens, layout, accessibility and rendering-parity contract.

## The playbooks

These skills are the runnable, machine-checked enforcement of the
[facta playbooks](https://github.com/Facta-Dev/ai-coding-playbook). Start with
[`PLAYBOOK_MASTER.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_MASTER.md) — the catalog, precedence and
cross-playbook invariants — then read
[`PLAYBOOK_DESKTOP_QT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_DESKTOP_QT.md) for this stack, and use this repository as
the worked example. The set has the master plus the platform playbooks indexed in the playbook set's README §3,
split into `_PART<n>` files where needed; the repository also ships thirteen
runnable kits (Go, Rust, Node.js, Python, Java, extension, desktop, desktop-electron, React
Native, Android, iOS, frontend, CLI), the model-routing guide and the
instruction-budget tooling. The shared contracts (`PLAYBOOK_URLS.md`,
`PLAYBOOK_TESTS.md`, `PLAYBOOK_SECURITY.md`, `PLAYBOOK_AUDIT.md`,
`PLAYBOOK_CLAUDE_CODE.md`) apply across the series.

This repository is one of the twenty-one implementations of the single playbook
set (the **1:n** series: `ai-coding-playbook` is the 1, the Beautiful
repositories are the n). It implements `PLAYBOOK_DESKTOP_QT.md`; the playbook governs this
repository, and implementation gaps are reported upstream. The rule is in
[`PLAYBOOK_MASTER_PART3.md` §12](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_MASTER_PART3.md).

Before this repository's build, review or port skills run, a system or change is designed under [`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md): the user-scope `blueprint` skill interviews, locks the stack, and hands off a self-contained bundle naming this repository as the implementation.


## Why

Qt rewards discipline and punishes shortcuts, especially on old hardware:

- A blocking call on the GUI thread freezes the window on a slow disk or a
  slow network.
- A widget per row makes a 100k-row list unusable.
- A lambda that captures `this` without the context-object connection crashes
  after the receiver dies.
- A Qt 5 API that compiles today disappears tomorrow.
- A secret in SQLite or a log is a breach on a shared machine.
- WebEngine in the main app blows the memory budget before any feature ships.

Beautiful Qt is the contract that catches those before review.

## Agent kit (Claude Code)

This repo carries the `desktop` kit plane from
[`ai-coding-playbook`](https://github.com/Facta-Dev/ai-coding-playbook):
`.claude/agents`, `.claude/skills`, `.claude/commands`, and the
`model-routing:ollama` block in `CLAUDE.md`.

The client agent plane (`.claude/agents/client`, `.claude/agents/core`,
`.claude/agents/security`, `.claude/agents/testing`) carries the review
agents for the pack's stack. Some agents in this pack are Facta-Dev
customizations of ei2 methodology agents (https://facta.dev/products/ei2),
used under their MIT license.

Verify or repair the wiring from the playbook checkout:

```
bash ai-coding-playbook/scripts/claude-kit/configure-repo.sh . --kit=desktop --check
```

`configure-repo.sh` is idempotent, never deletes, and backs up
`.claude/settings.json` under `.claude/backups/` before any merge.

## Toolchain

The repository is built and maintained with the same code-intelligence and
token stack as the Beautiful series, installed and wired by
[`ai-coding-playbook`](https://github.com/Facta-Dev/ai-coding-playbook):

| Tool | Role in this repository |
| --- | --- |
| [Archify](https://github.com/tt-a1i/archify) | Generates the repository diagrams in `docs/architecture/` as explorable HTML, typed JSON and SVG exports. |
| [Graphify](https://github.com/Graphify-Labs/graphify) | Builds the queryable knowledge graph at `graphify-out/graph.json`; `/graphify` and `graphify query` answer cross-file questions. |
| [CodeGraph](https://github.com/colbymchenry/codegraph) | Indexes symbols into `.codegraph/`; `codegraph explore`, `impact` and `affected` answer structural questions before grep. |
| [RTK](https://github.com/rtk-ai/rtk) | Token-optimized shell proxy: a `PreToolUse` hook rewrites commands and `rtk gain` reports the savings. |
| [Open Code Review](https://github.com/Facta-Dev/open-code-review) | Runs the deterministic review pre-pass: `ocr delegate` selects the reviewable files and rules, and `ocr review` adds line-level findings with a per-run model tier. |
| [claudectx](https://github.com/Horilla/claudectx) | Audits what the context loads and what it costs; `npx claudectx analyze` is read-only. |
| [Codebase Memory MCP](https://github.com/DeusData/codebase-memory-mcp) | Optional second code graph over MCP, with the startup timeouts its large binary needs. |
| [Understand Anything](https://github.com/Egonex-AI/Understand-Anything) | Codebase-comprehension plugin: layers, guided tours and the knowledge-graph dashboard. |
| [claude-code-cli-cost-tracker](https://github.com/Facta-Dev/claude-code-cli-cost-tracker) | Stop-hook accounting: per-model token totals, with USD, land in `.claude/costs.json`. |

`scripts/hooks/knowledge-sync.sh` runs `codegraph sync` and `graphify update`
after an edit and when a response ends; `scripts/hooks/cost-sync.sh` bills the
session. The `memory-ops` rule in `.claude/rules/memory-ops.md` makes the order
explicit: CodeGraph and Graphify before grep, the repository `MEMORY.md` before
re-deriving history. The indexes and the cost file are local to the checkout and
gitignored; nothing here is imported by the product build.

Install reference and the verified versions: [`PLAYBOOK_INSTALL.md` §4.2](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_INSTALL.md#42-code-intelligence-and-token-tools) and the [playbook README §4.4](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/README.md#44-the-ai-toolchain).

## Install

### Claude Code

```bash
/plugin marketplace add Facta-Dev/beautiful-qt
/plugin install beautiful-qt@beautiful-qt
```

### OpenAI Codex and ChatGPT

The repository ships a portable `plugin.json` with the `com.openai` interface
block. Point Codex at the repository, or package it with:

```bash
python3 scripts/package-openai-plugin.py --out beautiful-qt.zip
```

### Any agent

Copy `skills/qt-best-practices`, `skills/qt-review`, and `skills/qt-port` into
your agent's skills directory. Each skill is a `SKILL.md` plus a `references/`
digest; no runtime, no network.

## A worked example

Without the skill, an agent writes a loader that blocks the GUI thread and
leaks the reply:

```cpp
// Without the skill: a synchronous network call in a slot.
void InventoryView::refresh() {
  QNetworkAccessManager manager;
  QNetworkReply* reply = manager.get(QNetworkRequest(apiUrl()));
  reply->waitForFinished();
  const QByteArray body = reply->readAll();
  m_model->reset(parse(body));
}
```

Problems: the GUI thread blocks on the network; the manager and reply die at
the end of the slot; the model resets on every refresh; an error is
indistinguishable from an empty list.

With the skill, the ViewModel calls an async use case, the SDK owns the
network, and the model applies the result on the GUI thread:

```cpp
// With the skill: async use case, one status, result on the GUI thread.
void InventoryViewModel::refresh() {
  setStatus(Status::Loading);
  const auto requestId = ++m_requestId;
  m_useCases.listInventory().then(this, [this, requestId] (const Result<InventoryPage>& result) {
    if (requestId != m_requestId) return;  // a newer refresh superseded this one
    if (!result) {
      setStatus(statusFor(result.error()));
      return;
    }
    m_model->setRows(result->rows);
    setStatus(result->rows.isEmpty() ? Status::Empty : Status::Ready);
  });
}
```

The status enum, the layer contract and the threading rules are in
[`skills/qt-best-practices/references/qt-architecture.md`](skills/qt-best-practices/references/qt-architecture.md).

## The architecture contract

```text
Views (Widgets/QML) + ViewModels  ──►  application (use cases, ports)  ──►  domain
        ▲                                      ▲
        └── state + commands ──────────────────┘
adapters/out: SDK/HTTP · Realtime · SQLite · Keystore · Updater · Telemetry
platform: the only place with #ifdef Q_OS_*
```

| Layer | Owns | Must not touch |
|---|---|---|
| **domain** | Entities, rules, events | `QObject`, QtGui/Widgets/Network/Sql, OS APIs |
| **application** | Use cases, ports, policy, sync, outbox | widgets, network/sql adapters |
| **adapters/out** | SDK, realtime, SQLite, keystore, updater | views, viewmodels |
| **presentation** | ViewModels, Widgets/QML | SDK, storage, network directly |
| **platform** | Per-OS code | domain/application |

The unbreakable rules:

1. The GUI thread never blocks.
2. `#ifdef Q_OS_*` appears only under `platform/`.
3. Views never touch the SDK, storage or network.
4. ViewModels never touch widgets or windows; navigation is by route.
5. Errors are values; exceptions do not cross layers.

## Architecture diagrams

<p align="center">
  <img src="docs/architecture/c4-containers.svg" alt="C4 container view of the Beautiful Qt system: the operator and the Qt 6 desktop process on the GUI thread, the Backend API as the source of truth, the system browser carrying OIDC + PKCE, the OS keystore, the local SQLite projection and outbox, and the skills and lints gates framing the delivery" width="800">
</p>

The repository ships eight [Archify](https://github.com/tt-a1i/archify) diagrams under
[`docs/architecture/`](docs/architecture/README.md), each a standalone HTML page you can
open in a browser (inline SVG, dark/light themes, live motion), next to its source JSON
and an exported static SVG. The full index, including how the `auth`, `outbox` and
`database-dataflow` roles are adapted for a desktop client, is in
[`docs/architecture/README.md`](docs/architecture/README.md).

| Diagram | SVG | Description |
|---|---|---|
| [c4-containers](docs/architecture/c4-containers.html) | [svg](docs/architecture/c4-containers.svg) | architecture: the container view of the operator and the Qt 6 process on the GUI thread and worker pool, the Backend API as the source of truth, the system browser carrying OIDC + PKCE, the OS keystore and the SQLite (WAL) projection and outbox |
| [services-slices](docs/architecture/services-slices.architecture.html) | [svg](docs/architecture/services-slices.architecture.svg) | architecture: the module topology of presentation, application, domain, adapters, platform and contracts, each layer wall named with the gate that enforces it |
| [auth-algorithm](docs/architecture/auth-algorithm.workflow.html) | [svg](docs/architecture/auth-algorithm.workflow.svg) | workflow: the trust algorithm, from sign-in through the PKCE verifier and state, the system browser, the token endpoint and the OS keystore to rotation with reuse detection |
| [outbox-algorithm](docs/architecture/outbox-algorithm.workflow.html) | [svg](docs/architecture/outbox-algorithm.workflow.svg) | workflow: durable offline delivery, the optimistic row and its queued mutation in one SQLite transaction, the drain triggers, the idempotent SDK send and the retry-to-dead-letter path |
| [auth-sequence](docs/architecture/auth-sequence.sequence.html) | [svg](docs/architecture/auth-sequence.sequence.svg) | sequence: the full sign-in chain across the operator, the ViewModel, the system browser, the token endpoint and the OS keystore, then the refresh with reuse detection |
| [outbox-sequence](docs/architecture/outbox-sequence.sequence.html) | [svg](docs/architecture/outbox-sequence.sequence.svg) | sequence: the outbox trace in time, from the optimistic write and worker claim to the settle, plus the failure path that restores the value and ends in a dead letter |
| [database-dataflow](docs/architecture/database-dataflow.dataflow.html) | [svg](docs/architecture/database-dataflow.dataflow.svg) | dataflow: where state goes, from ViewModel commands into use cases, the SQLite projection and outbox, config files and the OS keystore, with the Backend API as the source of truth |
| [runtime-lifecycle](docs/architecture/runtime-lifecycle.lifecycle.html) | [svg](docs/architecture/runtime-lifecycle.lifecycle.svg) | lifecycle: process runtime states from start-up through the composition root, the view pair, steady state and the outbox drain to quit, with the single-instance, startup-budget and managed-policy gates |

## The lints config

[`lints/.clang-tidy`](lints/.clang-tidy) and
[`lints/.clang-format`](lints/.clang-format) are copy-in units:

- **clang-tidy:** `bugprone-*`, `performance-*`, `modernize-*`,
  `readability-*`, a reviewed `cppcoreguidelines-*` subset and `qt-*`, with
  warnings as errors and the naming conventions the skill uses.
- **clang-format:** the formatter; CI runs `--dry-run --Werror`.

[`scripts/check-lints.sh`](scripts/check-lints.sh) runs both on the example and
the violation harness. A missing tool prints a visible `SKIP`; CI installs the
tools and runs the same script. [`lints/check/`](lints/README.md) holds the
deliberate violations plus a clean control.

The runnable example in [`examples/minimal/`](examples/minimal/CMakeLists.txt)
is compiled and tested by [`scripts/check-build.sh`](scripts/check-build.sh)
when Qt is installed.

## What it does not do

- The skills contain instructions and reference text only. They make no
  network calls and collect no data ([PRIVACY.md](PRIVACY.md)).
- When a Qt/C++ toolchain is available, the skills run CMake, ctest,
  clang-format, and clang-tidy; without one, they work from the code alone.
- The lint config is a copy-in unit, not a dependency.
- The skills do not replace a reference-machine performance lab or a store
  review; they tell the agent what those must prove.

## Repository layout

```text
skills/
  qt-best-practices/   SKILL.md + references/ (Qt 6, patterns,
                       architecture, strict C++)
  qt-review/           SKILL.md (report format, ranking, waived gates)
  qt-port/             SKILL.md (Qt 5/QML/PySide/Electron/web → Qt 6)
lints/
  .clang-tidy          the drop-in checks
  .clang-format        the formatter
  check/               the violation harness + clean control
scripts/
  check-skill.py       frontmatter, links, evals, manifests
  check-examples.py    C++ block balance (offline gate)
  check-build.sh       CMake build + ctest of the example
  check-lints.sh       clang-format/clang-tidy (SKIP if absent)
  package-openai-plugin.py
tests/                 validator, wording, lints-config and gate tests
examples/
  minimal/             a runnable Qt Widgets example + QTest
  review-inventory.md  a full worked review
docs/
  architecture/        eight Archify diagrams (C4, slices, auth,
                       outbox, dataflow, lifecycle) + their index
```

## Sources

- The Qt 6 documentation (Widgets, Quick, model/view, threading, CMake,
  packaging, accessibility).
- The facta desktop handbook (`PLAYBOOK_DESKTOP_QT.md`): GUI thread, layers,
  MVVM, realtime, storage/outbox, performance budgets, enterprise policy.
- The C++ Core Guidelines and clang-tidy/clang-format documentation.

## Contributing

Rule proposals are welcome; open an issue with the
[rule template](.github/ISSUE_TEMPLATE/propose-a-rule.yml) and a source. A
rule without a source and a failing example is a preference, not a rule. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## Siblings

Beautiful Qt is part of the Beautiful series for the facta playbooks, the
21 implementations of [ai-coding-playbook](https://github.com/Facta-Dev/ai-coding-playbook):
[beautiful-android](https://github.com/Facta-Dev/beautiful-android),
[beautiful-cli](https://github.com/Facta-Dev/beautiful-cli),
[beautiful-cli-rust](https://github.com/Facta-Dev/beautiful-cli-rust),
[beautiful-desktop-gpui](https://github.com/Facta-Dev/beautiful-desktop-gpui),
[beautiful-devops](https://github.com/Facta-Dev/beautiful-devops),
[beautiful-devops-cli](https://github.com/Facta-Dev/beautiful-devops-cli),
[beautiful-devops-extension](https://github.com/Facta-Dev/beautiful-devops-extension),
[beautiful-devops-frontend](https://github.com/Facta-Dev/beautiful-devops-frontend),
[beautiful-devops-mobile](https://github.com/Facta-Dev/beautiful-devops-mobile),
[beautiful-electron](https://github.com/Facta-Dev/beautiful-electron),
[beautiful-extension](https://github.com/Facta-Dev/beautiful-extension),
[beautiful-go](https://github.com/Facta-Dev/beautiful-go),
[beautiful-ios](https://github.com/Facta-Dev/beautiful-ios),
[beautiful-j2ee](https://github.com/Facta-Dev/beautiful-j2ee),
[beautiful-mcp](https://github.com/Facta-Dev/beautiful-mcp),
[beautiful-nodejs](https://github.com/Facta-Dev/beautiful-nodejs),
[beautiful-python](https://github.com/Facta-Dev/beautiful-python),
[beautiful-react](https://github.com/Facta-Dev/beautiful-react),
[beautiful-react-native](https://github.com/Facta-Dev/beautiful-react-native),
[beautiful-rust](https://github.com/Facta-Dev/beautiful-rust).

The playbook is the normative 1 in the 1:n series; this repository is one of the
21 implementations, and every sibling ships the same three-skill shape.

## License

MIT — see [LICENSE](LICENSE).
