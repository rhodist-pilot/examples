---
name: EllipsisMeasure
repository: rhodist-pilot/ant-design
source: components/typography/Base/Ellipsis.tsx
framework: React
written or installed: written
owner: none
score: 57.4
findings:
  - color tokens
  - component description
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few hardcoded values
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - style overrides
  - test existence
  - theme compatibility
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# EllipsisMeasure

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title EllipsisMeasure
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["EllipsisMeasure"]{1.0000, 0.2400, 0.6667, 0.2778, 0.0000, 0.5000, 0.7500, 1.0000, 0.8000, 0.2500, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: enableMeasure, text, width, rows, children, onEllipsis, expanded. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 27.9 KB of code from outside its repository, most of it from @rc-component/util, is-mobile. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: text (slot). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 32. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 13 errors. This does not affect the score. _Effort: medium._

  <details>
  <summary>All 13</summary>

  - `Ellipsis.tsx:132`: React Hook useMemo has a missing dependency: 'nodeList'
  - `Ellipsis.tsx:132`: React Hook useMemo has unnecessary dependency: text
  - `Ellipsis.tsx:136`: React Hook useMemo has a complex expression in the dependency array.
  - `Ellipsis.tsx:136`: React Hook useMemo has missing dependencies: 'nodeList', and 'children'
  - `Ellipsis.tsx:136`: React Hook useMemo has unnecessary dependency: text
  - `Ellipsis.tsx:136`: Expected the dependency list for useMemo to be an array literal
  - `Ellipsis.tsx:158`: React Hook useLayoutEffect has a missing dependency: 'nodeLen'
  - `Ellipsis.tsx:163`: React Hook useLayoutEffect has a complex expression in the dependency array.
  - `Ellipsis.tsx:178`: React Hook useLayoutEffect has missing dependencies: 'nodeLen', 'rows', and 'onEllipsis'
  - `Ellipsis.tsx:209`: React Hook useLayoutEffect has a missing dependency: 'ellipsisHeight'
  - `Ellipsis.tsx:240`: React Hook useMemo has missing dependencies: 'rows', 'enableMeasure', 'canEllipsis', and 'children'
  - `Ellipsis.tsx:249`: React Hook useMemo has a complex expression in the dependency array.
  - `Ellipsis.tsx:249`: Expected the dependency list for useMemo to be an array literal

  </details>
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["MeasureText"] --> c["EllipsisMeasure"]
  c --> u0["Base"]
```

**Components built on EllipsisMeasure**

- [Base](antd-base.md)

## Similarity

```mermaid
quadrantChart
    title EllipsisMeasure
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    EllipsisMeasure: [0.93, 0.50] radius: 8, color: #1a7f37
    CssVarsDetailsMobile: [0.65, 0.62]
    InputOTP.Slot: [0.65, 0.78]
    WaNumberTicker: [0.65, 0.81]
    ComboboxItemIndicator: [0.64, 0.88]
    SegmentedControl.Indicator: [0.64, 0.87]
    SelectItemIndicator: [0.64, 0.88]
    WaCounter: [0.62, 0.85]
    CssVarsTable: [0.61, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CssVarsDetailsMobile](../rhodist-pilot-bits-ui/docs-cssvarsdetailsmobile.md) | docs | Svelte | 64.3 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in either: what it is for. |
| [InputOTP.Slot](../rhodist-pilot-spark-web/spark-ui-components-inputotp-slot.md) | @spark-ui/components | React | 74.0 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in either: what it is for. |
| [WaNumberTicker](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberticker.md) | @awesome.me/webawesome | Lit | 75.8 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for. |
| [ComboboxItemIndicator](../mui-base-ui/base-ui-react-comboboxitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for. Not found in ComboboxItemIndicator: what it is for and what it is made of. |
| [SegmentedControl.Indicator](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-indicator.md) | @spark-ui/components | React | 79.4 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for. Not found in SegmentedControl.Indicator: what it is for and what it is made of. |
| [SelectItemIndicator](../mui-base-ui/base-ui-react-selectitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for. Not found in SelectItemIndicator: what it is for and what it is made of. |
| [WaCounter](../rhodist-pilot-webawesome/awesome-me-webawesome-wacounter.md) | @awesome.me/webawesome | Lit | 78.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Only WaCounter has room for content. Not found in this one: what it is for. |
| [CssVarsTable](../rhodist-pilot-bits-ui/docs-cssvarstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, and have text that can be hidden and show content. | Only CssVarsTable has room for content in text. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
