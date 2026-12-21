---
name: MenuButton
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/menu/menu.ts
framework: Vue
written or installed: written
owner: none
score: 84.37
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
rhodist version: source-42e1f44fabbe
---

# MenuButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenuButton"]{1.0000, 1.0000, 1.0000, 0.0714, 0.7400, 1.0000, 0.7928, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, as, id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 22. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 506 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 39870 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6314 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["MenuButton"] --> u0["Dialog"]
  c --> u1["Menu"]
  c --> u2["MenuWithFloatingUi"]
  c --> u3["MenuWithPopper"]
  c --> u4["MenuWithTransition"]
  c --> u5["MenuWithTransitionAndPopper"]
  c --> u6["MultipleElements"]
```

**Components built on MenuButton**

- [Dialog](playground-vue-dialog.md)
- [Menu](playground-vue-menu.md)
- [MenuWithFloatingUi](playground-vue-menuwithfloatingui.md)
- [MenuWithPopper](playground-vue-menuwithpopper.md)
- [MenuWithTransition](playground-vue-menuwithtransition.md)
- [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md)
- [MultipleElements](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md)

## Similarity

```mermaid
quadrantChart
    title MenuButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuButton: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogTrigger: [0.32, 0.32]
    DialogTrigger · radix-ui/react-dialog: [0.32, 0.34]
    DialogTrigger · bits-ui: [0.31, 0.20]
    DropdownMenuTrigger: [0.31, 0.41]
    MenuTrigger: [0.31, 0.28]
    PopoverTrigger: [0.31, 0.34]
    DatePickerTrigger: [0.25, 0.14]
    DateRangePickerTrigger: [0.25, 0.14]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogTrigger](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can open a popup, open and close, control another part and be pressed. | Only this one can respond to keys. Not found in this one: what it is for. |
| [DialogTrigger · @radix-ui/react-dialog](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 74.5 | Both can open a popup, open and close, control another part and be pressed. | Only this one can respond to keys. Not found in this one: what it is for. |
| [DialogTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both can open a popup, open and close, control another part and respond to keys. | Only DialogTrigger · bits-ui can appear only sometimes, has a button that can be disabled, and has room for content in a button. Not found in this one: what it is for. |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 78.9 | Both can open a popup, open and close, control another part and respond to keys. | Only DropdownMenuTrigger can appear only sometimes, and has a button that can be disabled. Not found in this one: what it is for. |
| [MenuTrigger](../rhodist-pilot-bits-ui/bits-ui-menutrigger.md) | bits-ui | Svelte | 71.3 | Both can open a popup, open and close, control another part and respond to keys. | Only MenuTrigger can appear only sometimes, has a button that can be disabled, and has room for content in a button. Not found in either: what it is for. |
| [PopoverTrigger](../rhodist-pilot-primitives/radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 74.9 | Both can open a popup, open and close, control another part and be pressed. | Only this one can respond to keys. Only PopoverTrigger can appear only sometimes. Not found in this one: what it is for. |
| [DatePickerTrigger](../rhodist-pilot-bits-ui/bits-ui-datepickertrigger.md) | bits-ui | Svelte | 62.8 | Both can open a popup, open and close, control another part and respond to keys. | Only DatePickerTrigger can appear only sometimes, and has a button that can react to hover and be disabled. Not found in either: what it is for. |
| [DateRangePickerTrigger](../rhodist-pilot-bits-ui/bits-ui-daterangepickertrigger.md) | bits-ui | Svelte | 62.8 | Both can open a popup, open and close, control another part and respond to keys. | Only DateRangePickerTrigger can appear only sometimes, and has a button that can react to hover and be disabled. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
