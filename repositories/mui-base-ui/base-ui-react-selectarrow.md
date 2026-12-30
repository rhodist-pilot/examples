---
name: SelectArrow
repository: mui/base-ui
source: select/arrow/SelectArrow.mjs
framework: React
written or installed: installed
author: MUI Team
score: 84.62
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

# SelectArrow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectArrow
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SelectArrow"]{1.0000, 1.0000, 0.8000, 0.5714, 0.8572, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `SelectArrow.mjs:17`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SelectArrow.mjs:18`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SelectArrow.mjs:19`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

## Similarity

```mermaid
quadrantChart
    title SelectArrow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectArrow: [0.93, 0.50] radius: 8, color: #1a7f37
    Affix: [0.52, 0.41]
    Anchor: [0.52, 0.33]
    CalendarHeading: [0.52, 0.22]
    CommandGroup: [0.52, 0.27]
    CommandSeparator: [0.52, 0.25]
    DateRangeFieldDemo: [0.52, 0.08]
    DateRangePickerDemo: [0.52, 0.07]
    Folder: [0.52, 0.16]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Affix](../rhodist-pilot-ant-design/antd-affix.md) | antd | React | 79.3 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Affix: what it is for. |
| [Anchor](../rhodist-pilot-ant-design/antd-anchor.md) | antd | React | 74.2 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Anchor: what it is for. |
| [CalendarHeading](../rhodist-pilot-bits-ui/bits-ui-calendarheading.md) | bits-ui | Svelte | 68.1 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CalendarHeading: what it is for. |
| [CommandGroup](../rhodist-pilot-bits-ui/bits-ui-commandgroup.md) | bits-ui | Svelte | 70.9 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CommandGroup: what it is for. |
| [CommandSeparator](../rhodist-pilot-bits-ui/bits-ui-commandseparator.md) | bits-ui | Svelte | 69.8 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CommandSeparator: what it is for. |
| [DateRangeFieldDemo](../rhodist-pilot-bits-ui/docs-daterangefielddemo.md) | docs | Svelte | 59.7 | Both can be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [DateRangePickerDemo](../rhodist-pilot-bits-ui/docs-daterangepickerdemo.md) | docs | Svelte | 59.0 | Both can be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [Folder](../ant-design-x/ant-design-x-folder.md) | @ant-design/x | React | 64.3 | Both can be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
