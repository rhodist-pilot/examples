---
name: SelectIcon
repository: rhodist-pilot/primitives
source: packages/react/select/src/select.tsx
framework: React
written or installed: written
owner: none
score: 75.34
findings:
  - component description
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
rhodist version: source-28849daf2d67
---

# SelectIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SelectIcon"]{1.0000, 1.0000, 0.8333, 0.0714, 0.7800, 0.5000, 0.5667, 1.0000, 1.0000, 0.5000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeSelect, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 20 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 54563 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7103 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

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

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.span"] --> c["SelectIcon"]
```

## Similarity

```mermaid
quadrantChart
    title SelectIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectItemIndicator: [0.61, 0.43]
    CircularMeter.Value: [0.48, 0.44]
    ComboboxIcon: [0.48, 0.65]
    ItemIndicator: [0.48, 0.61]
    MenuCheckboxItemIndicator: [0.48, 0.69]
    MenuRadioItemIndicator: [0.48, 0.69]
    Meter.Value: [0.48, 0.49]
    MeterValue: [0.48, 0.63]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectItemIndicator](radix-ui-react-select-selectitemindicator.md) | @radix-ui/react-select | React | 71.1 | Both can appear elsewhere on the page, and have text that can be hidden and show content. | Only SelectItemIndicator can appear only sometimes. Not found in either: what it is for and what it is made of. |
| [CircularMeter.Value](../rhodist-pilot-spark-web/spark-ui-components-circularmeter-value.md) | @spark-ui/components | React | 71.7 | Both have text that can be hidden and show content. | Only this one can appear elsewhere on the page. Not found in this one: what it is for and what it is made of. Not found in CircularMeter.Value: what it is for. |
| [ComboboxIcon](../mui-base-ui/base-ui-react-comboboxicon.md) | @base-ui/react | React | 84.6 | Both have text that can be hidden and show content. | Only this one can appear elsewhere on the page. Not found in either: what it is for and what it is made of. |
| [ItemIndicator](../mui-base-ui/base-ui-react-itemindicator.md) | @base-ui/react | React | 82.1 | Both have text that can be hidden and show content. | Only this one can appear elsewhere on the page. Not found in either: what it is for and what it is made of. |
| [MenuCheckboxItemIndicator](../mui-base-ui/base-ui-react-menucheckboxitemindicator.md) | @base-ui/react | React | 86.9 | Both have text that can be hidden and show content. | Only this one can appear elsewhere on the page. Not found in either: what it is for and what it is made of. |
| [MenuRadioItemIndicator](../mui-base-ui/base-ui-react-menuradioitemindicator.md) | @base-ui/react | React | 86.9 | Both have text that can be hidden and show content. | Only this one can appear elsewhere on the page. Not found in either: what it is for and what it is made of. |
| [Meter.Value](../rhodist-pilot-spark-web/spark-ui-components-meter-value.md) | @spark-ui/components | React | 74.8 | Both have text that can be hidden and show content. | Only this one can appear elsewhere on the page. Not found in this one: what it is for and what it is made of. Not found in Meter.Value: what it is for. |
| [MeterValue](../mui-base-ui/base-ui-react-metervalue.md) | @base-ui/react | React | 83.2 | Both have text that can be hidden and show content. | Only this one can appear elsewhere on the page. Not found in either: what it is for and what it is made of. |
