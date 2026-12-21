---
name: SelectItem
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/select/components/select-item.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 73.11
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SelectItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SelectItem"]{1.0000, 1.0000, 0.7500, 0.2302, 0.0000, 0.7857, 0.9167, 1.0000, 0.6250, 1.0000, 1.0000, 1.0000}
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
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, children, child. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 80.0 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Mounted"] --> c["SelectItem"]
```

## Similarity

```mermaid
quadrantChart
    title SelectItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectItem · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    CommandItem: [0.62, 0.44]
    CommandLinkItem: [0.62, 0.44]
    SelectItem · base-ui/react: [0.61, 0.67]
    WaOption: [0.60, 0.52]
    ComboboxOption: [0.56, 0.57]
    ListboxOption: [0.56, 0.62]
    SelectItem · radix-ui/react-select: [0.47, 0.47]
    Select.Item: [0.35, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CommandItem](bits-ui-commanditem.md) | bits-ui | Svelte | 69.3 | Both have an option that can be pressed, react to hover, be selected and show content. | Only CommandItem has an option that can be disabled. Not found in CommandItem: what it is for. |
| [CommandLinkItem](bits-ui-commandlinkitem.md) | bits-ui | Svelte | 69.3 | Both have an option that can be pressed, react to hover, be selected and show content. | Only CommandLinkItem has an option that can be disabled. Not found in CommandLinkItem: what it is for. |
| [SelectItem · @base-ui/react](../mui-base-ui/base-ui-react-selectitem.md) | @base-ui/react | React | 83.4 | Both are options. Both have an option that can be pressed, react to hover, be selected and show content. | Only this one can appear only sometimes, and has room for content in an option and room for content. Only SelectItem · @base-ui/react has an option that can respond to keys and take focus. |
| [WaOption](../rhodist-pilot-webawesome/awesome-me-webawesome-waoption.md) | @awesome.me/webawesome | Lit | 74.0 | Both are options. Both have an option that can react to hover, be selected and show content, and have room for content in an option. | Only this one has an option that can be pressed, and has room for content. Only WaOption has an option that can be disabled, and has text that can be hidden. |
| [ComboboxOption](../rhodist-pilot-headlessui/headlessui-vue-comboboxoption.md) | @headlessui/vue | Vue | 77.3 | Both are options. Both have an option that can be pressed, react to hover, be selected and show content. | Only this one can appear only sometimes, and has room for content in an option and room for content. Only ComboboxOption has an option that can react to focus, take focus and be disabled. |
| [ListboxOption](../rhodist-pilot-headlessui/headlessui-vue-listboxoption.md) | @headlessui/vue | Vue | 80.2 | Both are options. Both have an option that can be pressed, react to hover, be selected and show content. | Only this one can appear only sometimes, and has room for content in an option and room for content. Only ListboxOption has an option that can react to focus, take focus and be disabled. |
| [SelectItem · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectitem.md) | @radix-ui/react-select | React | 71.5 | Both are options. Both have an option that can be pressed, react to hover, be selected and show content. | Only this one can appear only sometimes, and has room for content in an option and room for content. Only SelectItem · @radix-ui/react-select has an option that can carry a label, respond to keys and react to focus. |
| [Select.Item](../rhodist-pilot-spark-web/spark-ui-components-select-item.md) | @spark-ui/components | React | 80.0 | Both are options. Both have an option that can show content, and have room for content in an option. | Only this one has an option that can be pressed, react to hover and be selected. Only Select.Item has an option that can hold a value and be disabled. |
