---
name: ListboxOption
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/listbox/listbox.ts
framework: Vue
written or installed: written
owner: none
score: 80.19
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - ComboboxOption
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ListboxOption

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ListboxOption
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ListboxOption"]{1.0000, 1.0000, 0.7083, 0.0714, 0.8308, 1.0000, 0.6322, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, value, disabled, id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 36. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 724 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: value. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 46277 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["ListboxOption"] --> u0["Form"]
  c --> u1["Listbox"]
  c --> u2["MultipleElements"]
  c --> u3["MultiSelect"]
```

**Components built on ListboxOption**

- [Form](playground-vue-form.md)
- [Listbox](playground-vue-listbox.md)
- [MultipleElements](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md)
- [MultiSelect](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md)

## Similarity

```mermaid
quadrantChart
    title ListboxOption
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ListboxOption: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxOption: [0.89, 0.45]
    SelectItem · radix-ui/react-select: [0.72, 0.38]
    SelectItem · base-ui/react: [0.65, 0.55]
    SelectItem · bits-ui: [0.56, 0.38]
    WaOption: [0.55, 0.40]
    CommandItem: [0.50, 0.32]
    CommandLinkItem: [0.50, 0.32]
    Select.Item: [0.37, 0.50]
```

The most similar is ComboboxOption. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxOption](headlessui-vue-comboboxoption.md) | @headlessui/vue | Vue | 77.3 | Both are options. Both have an option that can react to focus, take focus, be pressed and react to hover. | — |
| [SelectItem · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectitem.md) | @radix-ui/react-select | React | 72.8 | Both are options. Both have an option that can react to focus, take focus, be pressed and react to hover. | Only SelectItem · @radix-ui/react-select can appear elsewhere on the page, and has an option that can carry a label and respond to keys. |
| [SelectItem · @base-ui/react](../mui-base-ui/base-ui-react-selectitem.md) | @base-ui/react | React | 83.4 | Both are options. Both have an option that can take focus, be pressed, react to hover and be selected. | Only this one has an option that can react to focus and be disabled. Only SelectItem · @base-ui/react has an option that can respond to keys. |
| [SelectItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selectitem.md) | bits-ui | Svelte | 73.1 | Both are options. Both have an option that can be pressed, react to hover, be selected and show content. | Only this one has an option that can react to focus, take focus and be disabled. Only SelectItem · bits-ui can appear only sometimes, and has room for content in an option and room for content. |
| [WaOption](../rhodist-pilot-webawesome/awesome-me-webawesome-waoption.md) | @awesome.me/webawesome | Lit | 74.0 | Both are options. Both have an option that can react to hover, be disabled, be selected and show content. | Only this one has an option that can react to focus, take focus and be pressed. Only WaOption can appear only sometimes, has text that can be hidden, and has room for content in an option. |
| [CommandItem](../rhodist-pilot-bits-ui/bits-ui-commanditem.md) | bits-ui | Svelte | 69.3 | Both have an option that can be pressed, react to hover, be disabled and be selected. | Only this one has an option that can react to focus and take focus. Only CommandItem can appear only sometimes, and has room for content in an option and room for content. Not found in CommandItem: what it is for. |
| [CommandLinkItem](../rhodist-pilot-bits-ui/bits-ui-commandlinkitem.md) | bits-ui | Svelte | 69.3 | Both have an option that can be pressed, react to hover, be disabled and be selected. | Only this one has an option that can react to focus and take focus. Only CommandLinkItem can appear only sometimes, and has room for content in an option and room for content. Not found in CommandLinkItem: what it is for. |
| [Select.Item](../rhodist-pilot-spark-web/spark-ui-components-select-item.md) | @spark-ui/components | React | 80.0 | Both are options. Both have an option that can be disabled and show content. | Only this one has an option that can react to focus, take focus and be pressed. Only Select.Item has an option that can hold a value, and has room for content in an option. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
