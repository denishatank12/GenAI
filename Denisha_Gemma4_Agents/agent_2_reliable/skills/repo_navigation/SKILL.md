---
name: repo_navigation
description: Focused recipes for locating Python definitions, callers, exports, and tests quickly.
---

# Repository navigation

- Find a definition: `grep -rn "def NAME\|class NAME" --include=*.py . | grep -v tests`
- Find usages: `grep -rn "NAME" --include=*.py . | grep -v tests | head -30`
- Find exports: inspect the nearest package `__init__.py` and `__all__`.
- Find tests: `grep -rln "MODULE_NAME" tests | head`
- Read 40–80 line windows around matches instead of whole files.
- Keep scratch files outside `/workspace`.
