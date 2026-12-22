---
name: ComboboxItemIndicator
repository: mui/base-ui
source: combobox/item-indicator/ComboboxItemIndicator.mjs
framework: React
written or installed: installed
author: MUI Team
score: 80.18
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ComboboxItemIndicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxItemIndicator
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["ComboboxItemIndicator"]{1.0000, 0.8333, 0.4571, 0.8572, 0.9167, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 18355 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ItemIndicator"] --> c["ComboboxItemIndicator"]
```

## Similarity

```mermaid
quadrantChart
    title ComboboxItemIndicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxItemIndicator: [0.93, 0.50] radius: 8, color: #1a7f37
    CssVarsDetailsMobile: [0.64, 0.24]
    CssVarsTable: [0.64, 0.16]
    DataAttrsTable: [0.64, 0.16]
    DataAttrsValueContent: [0.64, 0.25]
    EllipsisMeasure: [0.64, 0.12]
    InputOTP.Slot: [0.64, 0.40]
    PropsTable: [0.64, 0.18]
    PropsTypeContent: [0.64, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CssVarsDetailsMobile](../rhodist-pilot-bits-ui/docs-cssvarsdetailsmobile.md) | docs | Svelte | 64.3 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in CssVarsDetailsMobile: what it is for. |
| [CssVarsTable](../rhodist-pilot-bits-ui/docs-cssvarstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in CssVarsTable: what it is for. |
| [DataAttrsTable](../rhodist-pilot-bits-ui/docs-dataattrstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in DataAttrsTable: what it is for. |
| [DataAttrsValueContent](../rhodist-pilot-bits-ui/docs-dataattrsvaluecontent.md) | docs | Svelte | 65.1 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in DataAttrsValueContent: what it is for. |
| [EllipsisMeasure](../rhodist-pilot-ant-design/antd-ellipsismeasure.md) | antd | React | 57.4 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in EllipsisMeasure: what it is for. |
| [InputOTP.Slot](../rhodist-pilot-spark-web/spark-ui-components-inputotp-slot.md) | @spark-ui/components | React | 74.0 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in InputOTP.Slot: what it is for. |
| [PropsTable](../rhodist-pilot-bits-ui/docs-propstable.md) | docs | Svelte | 60.9 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in PropsTable: what it is for. |
| [PropsTypeContent](../rhodist-pilot-bits-ui/docs-propstypecontent.md) | docs | Svelte | 65.1 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in PropsTypeContent: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
