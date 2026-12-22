---
name: ListboxButton
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/listbox/listbox.ts
framework: Vue
written or installed: written
owner: none
score: 83.48
findings:
  - component description
  - edge case coverage
  - input documentation
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ListboxButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ListboxButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ListboxButton"]{1.0000, 1.0000, 1.0000, 0.0714, 0.7800, 1.0000, 0.6322, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 36. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 724 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 46277 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7026 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["ListboxButton"] --> u0["Form"]
  c --> u1["Listbox"]
  c --> u2["MultipleElements"]
  c --> u3["MultiSelect"]
```

**Components built on ListboxButton**

- [Form](playground-vue-form.md)
- [Listbox](playground-vue-listbox.md)
- [MultipleElements](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md)
- [MultiSelect](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md)

## Similarity

```mermaid
quadrantChart
    title ListboxButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ListboxButton: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogTrigger: [0.34, 0.22]
    DropdownMenuTrigger: [0.34, 0.44]
    MenuTrigger: [0.34, 0.30]
    DatePickerTrigger: [0.28, 0.16]
    DateRangePickerTrigger: [0.28, 0.16]
    PopoverTrigger: [0.28, 0.32]
    ComboboxButton: [0.27, 0.46]
    CollapsibleTrigger: [0.27, 0.22]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DialogTrigger](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can carry a label. Only DialogTrigger can appear only sometimes, and has room for content in a button. Not found in this one: what it is for. |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 79.7 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can carry a label. Only DropdownMenuTrigger can appear only sometimes. Not found in this one: what it is for. |
| [MenuTrigger](../rhodist-pilot-bits-ui/bits-ui-menutrigger.md) | bits-ui | Svelte | 71.3 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can carry a label. Only MenuTrigger can appear only sometimes, and has room for content in a button. Not found in either: what it is for. |
| [DatePickerTrigger](../rhodist-pilot-bits-ui/bits-ui-datepickertrigger.md) | bits-ui | Svelte | 62.8 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can carry a label. Only DatePickerTrigger can appear only sometimes, has a button that can react to hover, and has room for content in a button. Not found in either: what it is for. |
| [DateRangePickerTrigger](../rhodist-pilot-bits-ui/bits-ui-daterangepickertrigger.md) | bits-ui | Svelte | 62.8 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can carry a label. Only DateRangePickerTrigger can appear only sometimes, has a button that can react to hover, and has room for content in a button. Not found in either: what it is for. |
| [PopoverTrigger](../rhodist-pilot-bits-ui/bits-ui-popovertrigger.md) | bits-ui | Svelte | 73.0 | Both can open a popup, open and close, control another part and respond to keys. | Only this one can carry a label. Only PopoverTrigger can appear only sometimes, has a button that can react to hover, and has room for content in a button. Not found in either: what it is for. |
| [ComboboxButton](headlessui-vue-comboboxbutton.md) | @headlessui/vue | Vue | 81.3 | Both can open a popup, open and close, control another part and respond to keys. | Only ComboboxButton can take focus. Not found in either: what it is for. |
| [CollapsibleTrigger](../rhodist-pilot-bits-ui/bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both can open and close, control another part, respond to keys and be disabled. | Only this one can open a popup and carry a label. Only CollapsibleTrigger can appear only sometimes, and has room for content in a button. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
