---
name: WaNumberTicker
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/number-ticker/number-ticker.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 75.75
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - loading state handling
  - no known vulnerabilities
  - simple functions
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - WaCounter
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaNumberTicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaNumberTicker
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["WaNumberTicker"]{1.0000, 1.0000, 0.8583, 0.2857, 0.7000, 0.1667, 0.8792, 0.5000, 1.0000, 0.7500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 30.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 7.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### API Design

- **Input count.** The component takes 16 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: currency, easing. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaNumberTicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaNumberTicker: [0.93, 0.50] radius: 8, color: #1a7f37
    WaCounter: [0.77, 0.54]
    CssVarsDetailsMobile: [0.65, 0.31]
    EllipsisMeasure: [0.65, 0.19]
    InputOTP.Slot: [0.65, 0.52]
    ComboboxItemIndicator: [0.64, 0.57]
    SegmentedControl.Indicator: [0.64, 0.56]
    SelectItemIndicator: [0.64, 0.57]
    CssVarsTable: [0.61, 0.23]
```

The most similar is WaCounter. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaCounter](awesome-me-webawesome-wacounter.md) | @awesome.me/webawesome | Lit | 78.2 | Both are text. Both can appear only sometimes, and have text that can be hidden and show content. | Only WaCounter has room for content. |
| [CssVarsDetailsMobile](../rhodist-pilot-bits-ui/docs-cssvarsdetailsmobile.md) | docs | Svelte | 64.3 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in CssVarsDetailsMobile: what it is for. |
| [EllipsisMeasure](../rhodist-pilot-ant-design/antd-ellipsismeasure.md) | antd | React | 57.4 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in EllipsisMeasure: what it is for. |
| [InputOTP.Slot](../rhodist-pilot-spark-web/spark-ui-components-inputotp-slot.md) | @spark-ui/components | React | 77.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in InputOTP.Slot: what it is for. |
| [ComboboxItemIndicator](../mui-base-ui/base-ui-react-comboboxitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in ComboboxItemIndicator: what it is for and what it is made of. |
| [SegmentedControl.Indicator](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-indicator.md) | @spark-ui/components | React | 79.4 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in SegmentedControl.Indicator: what it is for and what it is made of. |
| [SelectItemIndicator](../mui-base-ui/base-ui-react-selectitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in SelectItemIndicator: what it is for and what it is made of. |
| [CssVarsTable](../rhodist-pilot-bits-ui/docs-cssvarstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, and have text that can be hidden and show content. | Only CssVarsTable has room for content in text. Not found in CssVarsTable: what it is for. |
