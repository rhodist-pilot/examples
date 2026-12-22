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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 30528 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7029 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### API Design

- **Input count.** The component takes 16 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: currency, easing. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
    InputOTP.Slot: [0.65, 0.47]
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
| [InputOTP.Slot](../rhodist-pilot-spark-web/spark-ui-components-inputotp-slot.md) | @spark-ui/components | React | 74.0 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in InputOTP.Slot: what it is for. |
| [ComboboxItemIndicator](../mui-base-ui/base-ui-react-comboboxitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in ComboboxItemIndicator: what it is for and what it is made of. |
| [SegmentedControl.Indicator](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-indicator.md) | @spark-ui/components | React | 79.4 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in SegmentedControl.Indicator: what it is for and what it is made of. |
| [SelectItemIndicator](../mui-base-ui/base-ui-react-selectitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in SelectItemIndicator: what it is for and what it is made of. |
| [CssVarsTable](../rhodist-pilot-bits-ui/docs-cssvarstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, and have text that can be hidden and show content. | Only CssVarsTable has room for content in text. Not found in CssVarsTable: what it is for. |
