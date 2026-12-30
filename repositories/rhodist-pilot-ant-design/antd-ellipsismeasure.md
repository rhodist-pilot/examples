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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: enableMeasure, text, width, rows, children, onEllipsis, expanded. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 27.9 KB of code from outside its repository, mostly from @rc-component/util, is-mobile. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: text (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Complexity.** One function has 32 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 13 errors. Fix each one. This does not affect the score. _Effort: medium._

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
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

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
    InputOTP.Slot: [0.65, 0.83]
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
| [InputOTP.Slot](../rhodist-pilot-spark-web/spark-ui-components-inputotp-slot.md) | @spark-ui/components | React | 77.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in either: what it is for. |
| [WaNumberTicker](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberticker.md) | @awesome.me/webawesome | Lit | 75.8 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for. |
| [ComboboxItemIndicator](../mui-base-ui/base-ui-react-comboboxitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for. Not found in ComboboxItemIndicator: what it is for and what it is made of. |
| [SegmentedControl.Indicator](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-indicator.md) | @spark-ui/components | React | 79.4 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for. Not found in SegmentedControl.Indicator: what it is for and what it is made of. |
| [SelectItemIndicator](../mui-base-ui/base-ui-react-selectitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for. Not found in SelectItemIndicator: what it is for and what it is made of. |
| [WaCounter](../rhodist-pilot-webawesome/awesome-me-webawesome-wacounter.md) | @awesome.me/webawesome | Lit | 78.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Only WaCounter has room for content. Not found in this one: what it is for. |
| [CssVarsTable](../rhodist-pilot-bits-ui/docs-cssvarstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, and have text that can be hidden and show content. | Only CssVarsTable has room for content in text. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
