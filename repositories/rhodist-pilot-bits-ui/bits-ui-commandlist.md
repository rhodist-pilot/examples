---
name: CommandList
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/command/components/command-list.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 62.72
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - focus management
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# CommandList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CommandList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["CommandList"]{0.9048, 1.0000, 0.3667, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.2000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, child, children, aria-label. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: id, ref, child, children, aria-label. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title CommandList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CommandList: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxOptions: [0.54, 0.78]
    SelectContent · radix-ui/react-select: [0.38, 0.70]
    ListboxOptions: [0.35, 0.82]
    RefOptionList · rc-component/tree-select: [0.31, 0.67]
    RefOptionList · rc-component/select: [0.31, 0.57]
    SelectList: [0.30, 0.82]
    ComboboxGroup: [0.26, 0.77]
    SelectContent · rc-component/select: [0.26, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-vue-comboboxoptions.md) | @headlessui/vue | Vue | 79.3 | Both are list boxes. Both have a list box that can carry a label and show content, and have room for content in a list box. | Only this one has room for content. Only ComboboxOptions has a list box that can be pressed and take several choices. |
| [SelectContent · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectcontent.md) | @radix-ui/react-select | React | 74.5 | Both are list boxes. Both can appear only sometimes, have a list box that can show content, and have room for content. | Only this one has a list box that can carry a label, and has room for content in a list box. Only SelectContent · @radix-ui/react-select can appear elsewhere on the page, respond to keys and take focus. |
| [ListboxOptions](../rhodist-pilot-headlessui/headlessui-vue-listboxoptions.md) | @headlessui/vue | Vue | 82.1 | Both are list boxes. Both have a list box that can carry a label and show content. | Only this one can appear only sometimes, and has room for content in a list box and room for content. Only ListboxOptions has a list box that can track an active item, run in a set direction and respond to keys. |
| [RefOptionList · @rc-component/tree-select](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) | @rc-component/tree-select | React | 72.7 | Both are list boxes. Both can appear only sometimes, and have a list box that can show content. | Only this one has a list box that can carry a label, and has room for content in a list box. Only RefOptionList · @rc-component/tree-select has text that can announce changes and show content, and has a list box that can be pressed. |
| [RefOptionList · @rc-component/select](../react-component-select/rc-component-select-refoptionlist.md) | @rc-component/select | React | 66.7 | Both are list boxes. Both can carry a label and appear only sometimes, and have a list box that can show content. | Only RefOptionList · @rc-component/select can be selected, has a list box that can be pressed, and has a group that can carry a label. |
| [SelectList](../mui-base-ui/base-ui-react-selectlist.md) | @base-ui/react | React | 82.2 | Both are list boxes. Both have a list box that can show content. | Only this one can appear only sometimes, has a list box that can carry a label, and has room for content in a list box. Only SelectList has a list box that can be read-only, scroll and take several choices. |
| [ComboboxGroup](../mui-base-ui/base-ui-react-comboboxgroup.md) | @base-ui/react | React | 79.0 | Both can carry a label, appear only sometimes and show content. | Only this one has room for content in a list box. Not found in ComboboxGroup: what it is for. |
| [SelectContent · @rc-component/select](../react-component-select/rc-component-select-selectcontent.md) | @rc-component/select | React | 77.4 | Both can carry a label, appear only sometimes and show content. | Not found in SelectContent · @rc-component/select: what it is for. |
