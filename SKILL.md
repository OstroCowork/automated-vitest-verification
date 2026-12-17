---
name: Automated Vitest & Regression Verification
slug: automated-vitest-verification
version: 1.0.0
category: testing
tags: [testing, vitest, unit-test, tdd, qa]
description: Structures fast, deterministic Vitest unit and integration test suites covering happy paths, edge cases, and security boundaries.
---

# Automated Vitest & Regression Verification

When adding features or fixing bugs, author deterministic Vitest tests following this workflow:

1. **Isolated Temp Fixtures**:
   - Use `fs.mkdtemp(path.join(os.tmpdir(), 'ostro-test-'))` for filesystem/SQLite tests and clean up in `afterEach`.
2. **Boundary & Negative Assertions**:
   - Test both valid contract inputs and rejection paths (malformed JSON, unauthorized access, empty arrays, timeout cancellation).
3. **Full Verification Gate**:
   - Run type-checking, asset validation, and `vitest run` until 100% green before completing any task.
