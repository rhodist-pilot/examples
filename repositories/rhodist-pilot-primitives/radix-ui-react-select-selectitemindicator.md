---
name: SelectItemIndicator
repository: rhodist-pilot/primitives
source: packages/react/select/src/select.tsx
framework: React
written or installed: written
owner: none
score: 70.26
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.4.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SelectItemIndicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectItemIndicator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SelectItemIndicator"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7800, 0.5000, 0.5667, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeSelect. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 20 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 54563 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7103 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 43. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1590 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix these 5 errors. This does not affect the score. _Effort: medium._
  - `select.tsx:456`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:456`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:1235`: Using a spread operator here creates a new object unnecessarily.
  - `select.tsx:1547`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:1547`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.span"] --> c["SelectItemIndicator"]
```

## Similarity

```mermaid
quadrantChart
    title SelectItemIndicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectItemIndicator: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectIcon: [0.61, 0.58]
    ComboboxItemIndicator: [0.50, 0.67]
    CssVarsDetailsMobile: [0.50, 0.40]
    CssVarsTable: [0.50, 0.33]
    DataAttrsTable: [0.50, 0.33]
    DataAttrsValueContent: [0.50, 0.41]
    EllipsisMeasure: [0.50, 0.29]
    InputOTP.Slot: [0.50, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectIcon](radix-ui-react-select-selecticon.md) | @radix-ui/react-select | React | 75.3 | Both can appear elsewhere on the page, and have text that can be hidden and show content. | Only this one can appear only sometimes. Not found in either: what it is for and what it is made of. |
| [ComboboxItemIndicator](../mui-base-ui/base-ui-react-comboboxitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Only this one can appear elsewhere on the page. Not found in either: what it is for and what it is made of. |
| [CssVarsDetailsMobile](../rhodist-pilot-bits-ui/docs-cssvarsdetailsmobile.md) | docs | Svelte | 64.3 | Both can appear only sometimes, and have text that can be hidden and show content. | Only this one can appear elsewhere on the page. Not found in this one: what it is for and what it is made of. Not found in CssVarsDetailsMobile: what it is for. |
| [CssVarsTable](../rhodist-pilot-bits-ui/docs-cssvarstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, and have text that can be hidden and show content. | Only this one can appear elsewhere on the page. Not found in this one: what it is for and what it is made of. Not found in CssVarsTable: what it is for. |
| [DataAttrsTable](../rhodist-pilot-bits-ui/docs-dataattrstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, and have text that can be hidden and show content. | Only this one can appear elsewhere on the page. Not found in this one: what it is for and what it is made of. Not found in DataAttrsTable: what it is for. |
| [DataAttrsValueContent](../rhodist-pilot-bits-ui/docs-dataattrsvaluecontent.md) | docs | Svelte | 65.1 | Both can appear only sometimes, and have text that can be hidden and show content. | Only this one can appear elsewhere on the page. Not found in this one: what it is for and what it is made of. Not found in DataAttrsValueContent: what it is for. |
| [EllipsisMeasure](../rhodist-pilot-ant-design/antd-ellipsismeasure.md) | antd | React | 57.4 | Both can appear only sometimes, and have text that can be hidden and show content. | Only this one can appear elsewhere on the page. Not found in this one: what it is for and what it is made of. Not found in EllipsisMeasure: what it is for. |
| [InputOTP.Slot](../rhodist-pilot-spark-web/spark-ui-components-inputotp-slot.md) | @spark-ui/components | React | 74.0 | Both can appear only sometimes, and have text that can be hidden and show content. | Only this one can appear elsewhere on the page. Not found in this one: what it is for and what it is made of. Not found in InputOTP.Slot: what it is for. |
