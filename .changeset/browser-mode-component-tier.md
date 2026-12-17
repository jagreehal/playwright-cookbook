---
"playwright-cookbook": patch
---

The `build-tested-components` skill runs its component tier in Vitest Browser Mode instead of jsdom, keeps claims in `.test.tsx` with stories only reaching states, shares data through `*.test-data.ts`, renders real children instead of `vi.mock`, and adds a property-based example for rules that hold for any input.
