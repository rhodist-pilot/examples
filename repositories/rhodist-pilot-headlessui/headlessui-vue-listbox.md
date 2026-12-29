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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, disabled, by, horizontal, modelValue, defaultValue, form, name, multiple, onUpdate:modelValue. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 36 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 724 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `listbox.ts:378`: Variable 'modelValue' is declared but never used. Unused variables should start with a '\_'.

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: modelValue, defaultValue. Add a type to each one. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 46.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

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
