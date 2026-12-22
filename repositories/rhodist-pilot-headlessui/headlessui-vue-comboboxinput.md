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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, static, unmount, displayValue, defaultValue, id, onChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 77. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1244 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `combobox.ts:1286`: Variable 'displayValue' is declared but never used. Unused variables should start with a '\_'.

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: displayValue. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 65237 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 30.4 KB of code from outside its repository, most of it from @tanstack/virtual-core, @tanstack/vue-virtual. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
