---
name: SelectBubbleInput
repository: rhodist-pilot/primitives
source: packages/react/select/src/select.tsx
framework: React
written or installed: written
owner: none
score: 71.36
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - few todos
  - form integration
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

# SelectBubbleInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectBubbleInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SelectBubbleInput"]{1.0000, 1.0000, 0.8000, 0.0714, 0.8308, 0.5000, 0.5667, 1.0000, 1.0000, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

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
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 20 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 54563 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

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

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.select"] --> c["SelectBubbleInput"]
```

## Similarity

```mermaid
quadrantChart
    title SelectBubbleInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectBubbleInput: [0.93, 0.50] radius: 8, color: #1a7f37
    Select.Items: [0.57, 0.58]
    SelectTrigger · radix-ui/react-select: [0.51, 0.56]
    ComboboxInput: [0.43, 0.58]
    Home: [0.40, 0.06]
    SelectTrigger · base-ui/react: [0.38, 0.67]
    CalendarMonthSelect: [0.37, 0.39]
    CalendarYearSelect: [0.37, 0.39]
    A11ySelect: [0.37, 0.30]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Select.Items](../rhodist-pilot-spark-web/spark-ui-components-select-items.md) | @spark-ui/components | React | 76.4 | Both are combo boxes. Both have a combo box that can work in a form, be required, be disabled and show content. | Only this one has a combo box that can be hidden and take focus, and has an option that can hold a value. Only Select.Items has a combo box that can carry a label. Not found in this one: what it is made of. |
| [SelectTrigger · @radix-ui/react-select](radix-ui-react-select-selecttrigger.md) | @radix-ui/react-select | React | 75.0 | Both are combo boxes. Both have a combo box that can be required, suggest entries, be disabled and show content. | Only this one has a combo box that can be hidden and work in a form, and has an option that can hold a value. Only SelectTrigger · @radix-ui/react-select has a combo box that can be pressed, respond to keys and control another part. Not found in this one: what it is made of. |
| [ComboboxInput](../rhodist-pilot-headlessui/headlessui-vue-comboboxinput.md) | @headlessui/vue | Vue | 76.1 | Both are combo boxes. Both have a combo box that can take focus, suggest entries, be disabled and show content. | Only this one has a combo box that can be hidden, work in a form and be required. Only ComboboxInput has a combo box that can track an active item, react to focus and respond to keys. Not found in this one: what it is made of. |
| [Home](../rhodist-pilot-headlessui/playground-react-react-page-examples-combobox-combobox-virtualized-cded9e83-home.md) | playground-react | React | 44.7 | Both are combo boxes. Both can appear elsewhere on the page, have an option that can hold a value, and have a combo box that can change a value and hold a value. | Only this one has a combo box that can work in a form, be required and take focus. Only Home can be read-only, has text that can show content, and has an icon that can draw a picture. Not found in this one: what it is made of. |
| [SelectTrigger · @base-ui/react](../mui-base-ui/base-ui-react-selecttrigger.md) | @base-ui/react | React | 81.6 | Both are combo boxes. Both have a combo box that can be required, take focus, show content and change a value. | Only this one has a combo box that can be hidden and work in a form, and has an option that can hold a value. Only SelectTrigger · @base-ui/react has a combo box that can be read-only, open a popup and be pressed. Not found in this one: what it is made of. |
| [CalendarMonthSelect](../rhodist-pilot-bits-ui/bits-ui-calendarmonthselect.md) | bits-ui | Svelte | 65.0 | Both are combo boxes. Both have an option that can hold a value, and have a combo box that can show content, change a value and hold a value. | Only this one has a combo box that can be hidden, work in a form and be required. Only CalendarMonthSelect has a combo box that can carry a label, and has an option that can be selected and show content. Not found in this one: what it is made of. |
| [CalendarYearSelect](../rhodist-pilot-bits-ui/bits-ui-calendaryearselect.md) | bits-ui | Svelte | 65.0 | Both are combo boxes. Both have an option that can hold a value, and have a combo box that can show content, change a value and hold a value. | Only this one has a combo box that can be hidden, work in a form and be required. Only CalendarYearSelect has a combo box that can carry a label, and has an option that can be selected and show content. Not found in this one: what it is made of. |
| [A11ySelect](../rhodist-pilot-spark-web/spark-a11yselect.md) | spark | React | 59.7 | Both have a combo box that can work in a form, be required and be disabled, and have an option that can hold a value. | This one is a combo box and A11ySelect is a region. Only this one has a combo box that can be hidden, take focus and suggest entries. Only A11ySelect has a combo box that can carry a label, and has an option that can be disabled and show content. Not found in this one: what it is made of. |
