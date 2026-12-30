---
name: Combobox
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/combobox/combobox.ts
framework: Vue
written or installed: written
owner: none
score: 73.42
findings:
  - component description
  - edge case coverage
  - few inputs
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - style overrides
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Combobox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Combobox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Combobox"]{1.0000, 0.8898, 0.0714, 0.8308, 1.0000, 0.5333, 1.0000, 0.8333, 0.2500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, disabled, by, modelValue, defaultValue, form, name, nullable, multiple, immediate, virtual, onUpdate:modelValue. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 77 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1244 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: modelValue, defaultValue, virtual. Add a type to each one. _Effort: medium._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 65.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 30.4 KB of code from outside its repository, mostly from @tanstack/virtual-core, @tanstack/vue-virtual. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Combobox"] --> u0["ComboboxCountries"]
  c --> u1["ComboboxOpenOnFocus"]
  c --> u2["ComboboxVirtualWithEmptyStates"]
  c --> u3["ComboboxWithPureTailwind"]
  c --> u4["CommandPalette"]
  c --> u5["CommandPaletteWithGroups"]
  c --> u6["Form"]
  c --> u7["MultiSelect"]
  c --> u8["VirtualExample"]
```

**Components built on Combobox**

- [ComboboxCountries](playground-vue-comboboxcountries.md)
- [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md)
- [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md)
- [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md)
- [CommandPalette](playground-vue-commandpalette.md)
- [CommandPaletteWithGroups](playground-vue-commandpalettewithgroups.md)
- [Form](playground-vue-form.md)
- [MultiSelect](playground-vue-playgrounds-vue-src-components-combobox-multi-select-multiselect.md)
- [VirtualExample](playground-vue-virtualexample.md)

## Similarity

```mermaid
quadrantChart
    title Combobox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Combobox: [0.93, 0.50] radius: 8, color: #1a7f37
    Listbox: [0.26, 0.56]
    Select.Item: [0.21, 0.61]
    Select.Placeholder: [0.21, 0.61]
    Dropdown: [0.16, 0.59]
    ResizableTextArea: [0.15, 0.54]
    Component: [0.15, 0.41]
    TableColumnResizer: [0.15, 0.37]
    DropdownMenu: [0.15, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Listbox](headlessui-vue-listbox.md) | @headlessui/vue | Vue | 77.0 | Both can open and close, hold a value, be disabled and show content. | Not found in either: what it is for. |
| [Select.Item](../rhodist-pilot-spark-web/spark-ui-components-select-item.md) | @spark-ui/components | React | 80.0 | Both can hold a value, be disabled and show content. | Only this one can open and close. Only Select.Item has room for content in an option. Not found in this one: what it is for. |
| [Select.Placeholder](../rhodist-pilot-spark-web/spark-ui-components-select-placeholder.md) | @spark-ui/components | React | 80.0 | Both can hold a value, be disabled and show content. | Only this one can open and close. Only Select.Placeholder has room for content in an option. Not found in this one: what it is for. |
| [Dropdown](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) | spark | Jetpack Compose | 78.6 | Both can open and close, hold a value and show content. | Only this one can be disabled. Only Dropdown can be pressed, has a combo box that can change a value, and has a menu in a combo box. Not found in this one: what it is for. |
| [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) | @rc-component/input | React | 75.9 | Both can hold a value, be disabled and show content. | Only this one can open and close. Only ResizableTextArea has a text field that can change a value. Not found in this one: what it is for. |
| [Component](../ankurk91-vue-flatpickr-component/vue-flatpickr-component-component.md) | vue-flatpickr-component | Vue | 67.9 | Both can hold a value and be disabled. | Only this one can open and close and show content. Only Component has a text field that can change a value. Not found in this one: what it is for. |
| [TableColumnResizer](../rhodist-pilot-spark-web/spark-ui-components-tablecolumnresizer.md) | @spark-ui/components | React | 65.6 | Both can hold a value and be disabled. | Only this one can open and close and show content. Only TableColumnResizer has a text field that can change a value. Not found in this one: what it is for. |
| [DropdownMenu](../rhodist-pilot-spark-android/spark-dropdownmenu.md) | spark | Jetpack Compose | 67.4 | Both can open and close. | Only this one can hold a value, be disabled and show content. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
