---
name: SelectTrigger
repository: rhodist-pilot/primitives
source: packages/react/select/src/select.tsx
framework: React
written or installed: written
owner: none
score: 73.89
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
rhodist version: source-42e1f44fabbe
---

# SelectTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SelectTrigger"]{1.0000, 1.0000, 0.9000, 0.0714, 0.8308, 0.5000, 0.5667, 1.0000, 0.5000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeSelect, disabled. _Effort: small._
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

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["PopperPrimitive.Anchor"] --> c["SelectTrigger"]
  p1["Primitive.button"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SelectTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectTrigger · radix-ui/react-select: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxInput: [0.62, 0.54]
    SelectTrigger · bits-ui: [0.60, 0.34]
    SelectTrigger · base-ui/react: [0.56, 0.63]
    CommandInput: [0.53, 0.43]
    SelectBubbleInput: [0.51, 0.46]
    Select.Items: [0.47, 0.54]
    Dropdown: [0.38, 0.58]
    ComboboxVirtualized: [0.36, 0.19]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxInput](../rhodist-pilot-headlessui/headlessui-vue-comboboxinput.md) | @headlessui/vue | Vue | 76.1 | Both are combo boxes. Both have a combo box that can respond to keys, suggest entries, control another part and be disabled. | Only this one can appear elsewhere on the page, and has a combo box that can be pressed and be required. Only ComboboxInput has a combo box that can track an active item, react to focus and take focus. |
| [SelectTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selecttrigger.md) | bits-ui | Svelte | 64.6 | Both are combo boxes. Both have a combo box that can be pressed, respond to keys, control another part and be disabled. | Only this one can appear elsewhere on the page, and has a combo box that can be required and suggest entries. Only SelectTrigger · bits-ui has a combo box that can open a popup and track an active item, and has room for content in a combo box. |
| [SelectTrigger · @base-ui/react](../mui-base-ui/base-ui-react-selecttrigger.md) | @base-ui/react | React | 81.6 | Both are combo boxes. Both have a combo box that can be pressed, be required, control another part and show content. | Only this one has a combo box that can respond to keys, suggest entries and be disabled. Only SelectTrigger · @base-ui/react has a combo box that can be read-only, open a popup and react to focus. |
| [CommandInput](../rhodist-pilot-bits-ui/bits-ui-commandinput.md) | bits-ui | Svelte | 69.6 | Both are combo boxes. Both have a combo box that can suggest entries, control another part, open and close and change a value. | Only this one has a combo box that can be pressed, be required and respond to keys. Only CommandInput has a combo box that can track an active item and carry a label, and has room for content. |
| [SelectBubbleInput](radix-ui-react-select-selectbubbleinput.md) | @radix-ui/react-select | React | 71.4 | Both are combo boxes. Both have a combo box that can be required, suggest entries, be disabled and show content. | Only this one has a combo box that can be pressed, respond to keys and control another part. Only SelectBubbleInput has a combo box that can be hidden and work in a form, and has an option that can hold a value. Not found in SelectBubbleInput: what it is made of. |
| [Select.Items](../rhodist-pilot-spark-web/spark-ui-components-select-items.md) | @spark-ui/components | React | 76.4 | Both are combo boxes. Both have a combo box that can be required, be disabled, show content and change a value. | Only this one has a combo box that can be pressed, respond to keys and suggest entries. Only Select.Items has a combo box that can work in a form and carry a label, and has room for content in a combo box. |
| [Dropdown](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) | spark | Jetpack Compose | 78.6 | Both are combo boxes. Both can be pressed, and have a combo box that can open and close, change a value and hold a value. | Only this one has a combo box that can be required, respond to keys and suggest entries. Only Dropdown has a menu that can open and close and show content, and has a menu in a combo box. |
| [ComboboxVirtualized](../rhodist-pilot-headlessui/playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both are combo boxes. Both have a combo box that can respond to keys, suggest entries, control another part and be disabled. | Only this one can appear elsewhere on the page, and has a combo box that can be required. Only ComboboxVirtualized has an option that can hold a value, and has a combo box that can track an active item and react to focus. |
