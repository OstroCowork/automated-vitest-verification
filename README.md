# Automated Vitest & Regression Verification (`automated-vitest-verification`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-skills-7c3aed.svg)](https://marketplace.ostrojs.com/skills/automated-vitest-verification)
[![Category](https://img.shields.io/badge/Category-testing-f59e0b.svg)](https://marketplace.ostrojs.com/skills/automated-vitest-verification)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/skills/automated-vitest-verification)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fskills-1f2937.svg)](https://github.com/OstroCowork/automated-vitest-verification)

Structures fast, deterministic Vitest unit and integration test suites covering happy paths, edge cases, and security boundaries.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`ostro.manifest.json`](./ostro.manifest.json) | Canonical skill package manifest, governance metadata, and repository links |
| [`SKILL.md`](./SKILL.md) | Primary skill instructions, frontmatter metadata, and Vitest verification workflow |
| [`references/test-patterns.md`](./references/test-patterns.md) | Deterministic test pattern quick-reference for temp dirs and error code assertions |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Scope & Activation

- **Extension Type:** `skills`
- **Category:** `testing`
- **Publisher Tier:** `official_default`
- **Audience:** `agent_callable`
- **Removable:** `true`
- **Activation Tags:** `testing`, `vitest`, `unit-test`, `tdd`, `qa`

---

## Core Rules & Checklists (`SKILL.md`)

When adding features or fixing bugs, author deterministic Vitest tests following this 3-part workflow:

1. **Isolated Temp Fixtures**
   - Use `fs.mkdtemp(path.join(os.tmpdir(), 'ostro-test-'))` for filesystem and SQLite tests.
   - Clean up temporary fixtures reliably in `afterEach`.
2. **Boundary & Negative Assertions**
   - Cover both valid contract inputs and rejection paths: malformed JSON, unauthorized access, empty arrays, and timeout cancellation.
3. **Full Verification Gate**
   - Run type-checking, asset validation, and `vitest run` until 100% green before completing any task.

---

## Included References (`references/`)

- **[`references/test-patterns.md`](./references/test-patterns.md)** — *Deterministic Test Patterns*:
  - Prefer real temporary directories over brittle `fs` mocks.
  - Assert exact error codes (`errorCode`) on validation failures.

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/skills/automated-vitest-verification](https://marketplace.ostrojs.com/skills/automated-vitest-verification)
- **Repository:** [https://github.com/OstroCowork/automated-vitest-verification](https://github.com/OstroCowork/automated-vitest-verification)
- **Issues:** [https://github.com/OstroCowork/automated-vitest-verification/issues](https://github.com/OstroCowork/automated-vitest-verification/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
