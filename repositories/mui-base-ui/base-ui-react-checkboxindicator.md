---
name: CheckboxIndicator
repository: mui/base-ui
source: checkbox/indicator/CheckboxIndicator.mjs
framework: React
written or installed: installed
author: MUI Team
score: 84.93
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CheckboxIndicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxIndicator
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["CheckboxIndicator"]{1.0000, 0.8500, 0.5714, 0.8572, 1.0000, 1.0000, 0.2500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 19.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `CheckboxIndicator.mjs:19`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `CheckboxIndicator.mjs:20`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `CheckboxIndicator.mjs:21`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

## Similarity

```mermaid
quadrantChart
    title CheckboxIndicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxIndicator: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarFallback: [0.71, 0.29]
    BitsConfigDirectionTest: [0.71, 0.26]
    RadioIndicator: [0.71, 0.50]
    Time: [0.71, 0.25]
    WaFormatDate: [0.71, 0.29]
    WaRelativeTime: [0.71, 0.30]
    Divider.Content: [0.67, 0.42]
    RatingDisplay.Count: [0.67, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarFallback](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 72.5 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [RadioIndicator](base-ui-react-radioindicator.md) | @base-ui/react | React | 84.9 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [Time](../rhodist-pilot-naive-ui/naive-ui-time.md) | naive-ui | Vue | 70.1 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [WaFormatDate](../rhodist-pilot-webawesome/awesome-me-webawesome-waformatdate.md) | @awesome.me/webawesome | Lit | 72.6 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [WaRelativeTime](../rhodist-pilot-webawesome/awesome-me-webawesome-warelativetime.md) | @awesome.me/webawesome | Lit | 73.1 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [Divider.Content](../rhodist-pilot-spark-web/spark-ui-components-divider-content.md) | @spark-ui/components | React | 80.1 | Both are text. Both can appear only sometimes, and have text that can show content. | Only Divider.Content has room for content in text. |
| [RatingDisplay.Count](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplay-count.md) | @spark-ui/components | React | 77.5 | Both are text. Both can appear only sometimes, and have text that can show content. | Only RatingDisplay.Count has room for content in text. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
