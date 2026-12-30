---
name: ComboboxInput
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/combobox/combobox.ts
framework: Vue
written or installed: written
owner: none
score: 76.09
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few todos
  - focus management
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ComboboxInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ComboboxInput"]{0.8148, 1.0000, 0.8809, 0.0714, 0.8308, 1.0000, 0.5333, 1.0000, 0.8571, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, static, unmount, displayValue, defaultValue, id, onChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 77 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1244 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `combobox.ts:1286`: Variable 'displayValue' is declared but never used. Unused variables should start with a '\_'.

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: displayValue. Add a type to each one. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 65.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 30.4 KB of code from outside its repository, mostly from @tanstack/virtual-core, @tanstack/vue-virtual. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["ComboboxInput"] --> u0["ComboboxCountries"]
  c --> u1["ComboboxOpenOnFocus"]
  c --> u2["ComboboxVirtualWithEmptyStates"]
  c --> u3["ComboboxWithPureTailwind"]
  c --> u4["CommandPalette"]
  c --> u5["CommandPaletteWithGroups"]
  c --> u6["Form"]
  c --> u7["MultiSelect"]
  c --> u8["VirtualExample"]
```

**Components built on ComboboxInput**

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
    title ComboboxInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxInput: [0.93, 0.50] radius: 8, color: #1a7f37
    CommandInput: [0.64, 0.39]
    SelectTrigger · radix-ui/react-select: [0.62, 0.48]
    SelectTrigger · bits-ui: [0.57, 0.31]
    SelectTrigger · base-ui/react: [0.57, 0.59]
    ComboboxVirtualized: [0.47, 0.15]
    SelectBubbleInput: [0.43, 0.42]
    Select.Items: [0.43, 0.51]
    CommandPalette: [0.35, 0.10]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CommandInput](../rhodist-pilot-bits-ui/bits-ui-commandinput.md) | bits-ui | Svelte | 69.6 | Both are combo boxes. Both have a combo box that can track an active item, suggest entries, control another part and carry a label. | Only this one has a combo box that can react to focus, respond to keys and take focus. Only CommandInput can appear only sometimes, and has room for content. |
| [SelectTrigger · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selecttrigger.md) | @radix-ui/react-select | React | 75.0 | Both are combo boxes. Both have a combo box that can respond to keys, suggest entries, control another part and be disabled. | Only this one has a combo box that can track an active item, react to focus and take focus. Only SelectTrigger · @radix-ui/react-select can appear elsewhere on the page, and has a combo box that can be pressed and be required. |
| [SelectTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selecttrigger.md) | bits-ui | Svelte | 64.6 | Both are combo boxes. Both have a combo box that can track an active item, respond to keys, control another part and be disabled. | Only this one has a combo box that can react to focus, take focus and suggest entries. Only SelectTrigger · bits-ui has a combo box that can open a popup and be pressed, and has room for content in a combo box. |
| [SelectTrigger · @base-ui/react](../mui-base-ui/base-ui-react-selecttrigger.md) | @base-ui/react | React | 81.6 | Both are combo boxes. Both have a combo box that can react to focus, take focus, control another part and carry a label. | Only this one has a combo box that can track an active item, respond to keys and suggest entries. Only SelectTrigger · @base-ui/react has a combo box that can be read-only, open a popup and be pressed. |
| [ComboboxVirtualized](playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both are combo boxes. Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only ComboboxVirtualized has an option that can hold a value and react to focus, and has a list box that can be pressed. |
| [SelectBubbleInput](../rhodist-pilot-primitives/radix-ui-react-select-selectbubbleinput.md) | @radix-ui/react-select | React | 71.4 | Both are combo boxes. Both have a combo box that can take focus, suggest entries, be disabled and show content. | Only this one has a combo box that can track an active item, react to focus and respond to keys. Only SelectBubbleInput has a combo box that can be hidden, work in a form and be required. Not found in SelectBubbleInput: what it is made of. |
| [Select.Items](../rhodist-pilot-spark-web/spark-ui-components-select-items.md) | @spark-ui/components | React | 76.4 | Both are combo boxes. Both have a combo box that can be disabled, carry a label, show content and change a value. | Only this one has a combo box that can track an active item, react to focus and respond to keys. Only Select.Items has a combo box that can work in a form and be required, and has room for content in a combo box. |
| [CommandPalette](playground-vue-commandpalette.md) | playground-vue | Vue | 52.4 | Both have a combo box that can track an active item, react to focus, respond to keys and take focus. | Only CommandPalette has a list box that can be pressed and take several choices, and has an option that can react to focus. Not found in CommandPalette: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
