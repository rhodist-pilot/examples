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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, disabled, by, modelValue, defaultValue, form, name, nullable, multiple, immediate, virtual, onUpdate:modelValue. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 77. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1244 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: modelValue, defaultValue, virtual. _Effort: medium._
- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 65237 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 30.4 KB of code from outside its repository, most of it from @tanstack/virtual-core, @tanstack/vue-virtual. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
