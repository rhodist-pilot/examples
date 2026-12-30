---
name: SegmentedControl.Indicator
repository: rhodist-pilot/spark-web
source: packages/components/src/segmented-control/SegmentedControlIndicator.tsx
framework: React
written or installed: written
owner: none
score: 79.4
findings:
  - component description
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
rhodist version: source-253f0ffe9790
---

# SegmentedControl.Indicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SegmentedControl.Indicator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SegmentedControl.Indicator"]{1.0000, 1.0000, 0.8333, 0.5625, 0.7400, 0.1667, 1.0000, 0.8819, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SegmentedControl.Indicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SegmentedControl.Indicator: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxItemIndicator: [0.64, 0.51]
    CssVarsDetailsMobile: [0.64, 0.25]
    CssVarsTable: [0.64, 0.17]
    DataAttrsTable: [0.64, 0.17]
    DataAttrsValueContent: [0.64, 0.26]
    EllipsisMeasure: [0.64, 0.13]
    InputOTP.Slot: [0.64, 0.46]
    PropsTable: [0.64, 0.19]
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
| [InputOTP.Slot](spark-ui-components-inputotp-slot.md) | @spark-ui/components | React | 77.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in InputOTP.Slot: what it is for. |
| [PropsTable](../rhodist-pilot-bits-ui/docs-propstable.md) | docs | Svelte | 60.9 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in PropsTable: what it is for. |
