---
name: Listbox
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/listbox/listbox.ts
framework: Vue
written or installed: written
owner: none
score: 77.04
findings:
  - component description
  - edge case coverage
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - style overrides
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Listbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Listbox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Listbox"]{1.0000, 0.9222, 0.0714, 0.8308, 1.0000, 0.6322, 1.0000, 0.8000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, disabled, by, horizontal, modelValue, defaultValue, form, name, multiple, onUpdate:modelValue. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 36. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 724 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `listbox.ts:378`: Variable 'modelValue' is declared but never used. Unused variables should start with a '\_'.

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: modelValue, defaultValue. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 46277 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Listbox · @headlessui/vue"] --> u0["Form"]
  c --> u1["Listbox · playground-vue"]
  c --> u2["MultipleElements"]
  c --> u3["MultiSelect"]
```

**Components built on Listbox**

- [Form](playground-vue-form.md)
- [Listbox · playground-vue](playground-vue-listbox.md)
- [MultipleElements](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md)
- [MultiSelect](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md)

## Similarity

```mermaid
quadrantChart
    title Listbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Listbox: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox: [0.26, 0.44]
    Select.Item: [0.21, 0.55]
    Select.Placeholder: [0.21, 0.55]
    Dropdown: [0.16, 0.53]
    ResizableTextArea: [0.15, 0.48]
    Component: [0.15, 0.35]
    TableColumnResizer: [0.15, 0.31]
    DropdownMenu: [0.15, 0.34]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Combobox](headlessui-vue-combobox.md) | @headlessui/vue | Vue | 73.4 | Both can open and close, hold a value, be disabled and show content. | Not found in either: what it is for. |
| [Select.Item](../rhodist-pilot-spark-web/spark-ui-components-select-item.md) | @spark-ui/components | React | 80.0 | Both can hold a value, be disabled and show content. | Only this one can open and close. Only Select.Item has room for content in an option. Not found in this one: what it is for. |
| [Select.Placeholder](../rhodist-pilot-spark-web/spark-ui-components-select-placeholder.md) | @spark-ui/components | React | 80.0 | Both can hold a value, be disabled and show content. | Only this one can open and close. Only Select.Placeholder has room for content in an option. Not found in this one: what it is for. |
| [Dropdown](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) | spark | Jetpack Compose | 78.6 | Both can open and close, hold a value and show content. | Only this one can be disabled. Only Dropdown can be pressed, has a combo box that can change a value, and has a menu in a combo box. Not found in this one: what it is for. |
| [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) | @rc-component/input | React | 75.9 | Both can hold a value, be disabled and show content. | Only this one can open and close. Only ResizableTextArea has a text field that can change a value. Not found in this one: what it is for. |
| [Component](../ankurk91-vue-flatpickr-component/vue-flatpickr-component-component.md) | vue-flatpickr-component | Vue | 67.9 | Both can hold a value and be disabled. | Only this one can open and close and show content. Only Component has a text field that can change a value. Not found in this one: what it is for. |
| [TableColumnResizer](../rhodist-pilot-spark-web/spark-ui-components-tablecolumnresizer.md) | @spark-ui/components | React | 65.6 | Both can hold a value and be disabled. | Only this one can open and close and show content. Only TableColumnResizer has a text field that can change a value. Not found in this one: what it is for. |
| [DropdownMenu](../rhodist-pilot-spark-android/spark-dropdownmenu.md) | spark | Jetpack Compose | 67.4 | Both can open and close. | Only this one can hold a value, be disabled and show content. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
