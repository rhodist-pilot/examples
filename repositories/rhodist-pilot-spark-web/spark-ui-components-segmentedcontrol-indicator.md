---
name: SegmentedControl.Indicator
repository: rhodist-pilot/spark-web
source: packages/components/src/segmented-control/SegmentedControlIndicator.tsx
framework: React
written or installed: written
owner: none
score: 78.6
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SegmentedControl.Indicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SegmentedControl.Indicator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SegmentedControl.Indicator"]{1.0000, 1.0000, 0.8333, 0.5625, 0.7400, 0.1667, 1.0000, 0.8819, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 3.4 KB of code from outside its repository, most of it from class-variance-authority, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, className. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SegmentedControl.Indicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SegmentedControl.Indicator: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxItemIndicator: [0.64, 0.53]
    CssVarsDetailsMobile: [0.64, 0.26]
    CssVarsTable: [0.64, 0.19]
    DataAttrsTable: [0.64, 0.19]
    DataAttrsValueContent: [0.64, 0.28]
    EllipsisMeasure: [0.64, 0.15]
    InputOTP.Slot: [0.64, 0.42]
    PropsTable: [0.64, 0.21]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxItemIndicator](../mui-base-ui/base-ui-react-comboboxitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [CssVarsDetailsMobile](../rhodist-pilot-bits-ui/docs-cssvarsdetailsmobile.md) | docs | Svelte | 64.3 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in CssVarsDetailsMobile: what it is for. |
| [CssVarsTable](../rhodist-pilot-bits-ui/docs-cssvarstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in CssVarsTable: what it is for. |
| [DataAttrsTable](../rhodist-pilot-bits-ui/docs-dataattrstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in DataAttrsTable: what it is for. |
| [DataAttrsValueContent](../rhodist-pilot-bits-ui/docs-dataattrsvaluecontent.md) | docs | Svelte | 65.1 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in DataAttrsValueContent: what it is for. |
| [EllipsisMeasure](../rhodist-pilot-ant-design/antd-ellipsismeasure.md) | antd | React | 57.4 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in EllipsisMeasure: what it is for. |
| [InputOTP.Slot](spark-ui-components-inputotp-slot.md) | @spark-ui/components | React | 74.0 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in InputOTP.Slot: what it is for. |
| [PropsTable](../rhodist-pilot-bits-ui/docs-propstable.md) | docs | Svelte | 60.9 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in PropsTable: what it is for. |
