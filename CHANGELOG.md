# Changelog

All notable changes to this project are listed here. Versions follow
[Semantic Versioning](https://semver.org/), and the version lives in
`.claude-plugin/plugin.json`.

## 2026-12-14

### Added

- `design-critique-reviewer` joins the client agent plane
  (`.claude/agents/client/`): a Facta-Dev customization of the ei2
  `specialist-design` methodology (*Specialist Design — Design-Role Family
  Archetype*, MIT). It keeps the source's reasoning — foundation-first
  systems design, 1–3 disciplines per critique, the Present / Fabricated /
  Absent audit with quoted evidence, and the accessibility and
  honest-evidence guardrails — and re-anchors every citation to this pack's
  Qt 6 contract, reporting in the `qt-review` shape plus one design-posture
  line. Provenance also recorded in `.claude/agents/client/CREDITS.md` and
  the README's Agent kit section.

### Changed

- The sibling registry was updated to the twenty-one implementations of the
  playbook series: [`beautiful-devops-cli`](https://github.com/Facta-Dev/beautiful-devops-cli),
  [`beautiful-devops-mobile`](https://github.com/Facta-Dev/beautiful-devops-mobile),
  and [`beautiful-devops-extension`](https://github.com/Facta-Dev/beautiful-devops-extension)
  joined the Beautiful series, and the README count and the cross-repo
  relationship rule (`.claude/rules/playbooks.md`) now read twenty-one.
- Recorded the previous session's housekeeping with it: the hook scripts were
  synced to the canonical copies, `.gitignore` ignores the cost-sync sidecar
  files (`1ee925c`, `10da354`), and the gates and hooks carry the fixes from
  the Open Code Review round (`5719704`).
- Established the changelog convention: every change to this repository
  ships a dated entry here in the same change; README.md carries the
  synthesis and link.

## [Unreleased]

## [0.1.2] - 2026-12-14

Released with this date's content: see the details below.


- Added an Open Code Review (`ocr`) pre-pass to the `review` skill: `ocr delegate preview|rule` selects the reviewable files and seeds the rule set, and a native `ocr review --model <tier>` pass can fold its line-level findings into the verdict.
- Added [`beautiful-devops`](https://github.com/Facta-Dev/beautiful-devops) as the fifteenth implementation; the series now reads fifteen implementations in the README and routing rule. The kit count stays thirteen.

- Added [`beautiful-mcp`](https://github.com/Facta-Dev/beautiful-mcp) as the fourteenth implementation; the series now reads fourteen implementations in the README and routing rule. The kit count stays thirteen.

- Documented the pre-code design contract ([`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md)) in the routing rule and README; corrected the series count to thirteen.

### Added

- **Three skills for Qt 6 / C++20.** `qt-best-practices` steers new desktop
  code toward a sacred GUI thread, a widget-free domain/application, MVVM with
  bindable QObject ViewModels, QAbstractItemModel lists, ownership and
  lifetimes, the async SDK and realtime ports, SQLite and the outbox, signed
  updates, accessibility and the low-end performance budget. `qt-review`
  reviews a screen, ViewModel, model, thread boundary, adapter, CMake graph or
  diff and ranks architecture and GUI-thread contracts first. `qt-port` ports
  Qt 5, QML, PySide/PyQt, Electron or web screens to Qt 6 C++.
- **A drop-in clang-tidy and clang-format config.** `lints/.clang-tidy` pins
  the bugprone/performance/modernize/readability checks, the reviewed
  cppcoreguidelines subset and the Qt checks, with warnings as errors;
  `lints/.clang-format` is the formatter.
- **A runnable example and proof gates.** `examples/minimal/` is a Qt Widgets
  app with a ViewModel and a QTest; `scripts/check-build.sh` compiles and
  tests it when Qt is installed. `scripts/check-lints.sh` runs clang-format
  and clang-tidy, with a visible SKIP when a tool is absent.
- **A validator and a test suite.** `scripts/check-skill.py` checks
  frontmatter, links, eval cases and the plugin manifests; the offline
  `scripts/check-examples.py` checks every C++ block; `tests/` covers the
  validator, wording, lints config and gates.
- **A worked review.** `examples/review-inventory.md` shows the report shape
  and the architecture-first ranking on a small inventory window.

[Unreleased]: https://github.com/Facta-Dev/beautiful-qt/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/Facta-Dev/beautiful-qt/compare/v0.1.1...v0.1.2
