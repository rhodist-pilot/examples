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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: id, ref, children, child. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 80.0 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
    SelectItem · radix-ui/react-select: [0.47, 0.50]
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
| [SelectItem · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectitem.md) | @radix-ui/react-select | React | 72.8 | Both are options. Both have an option that can be pressed, react to hover, be selected and show content. | Only this one can appear only sometimes, and has room for content in an option and room for content. Only SelectItem · @radix-ui/react-select has an option that can carry a label, respond to keys and react to focus. |
| [Select.Item](../rhodist-pilot-spark-web/spark-ui-components-select-item.md) | @spark-ui/components | React | 80.0 | Both are options. Both have an option that can show content, and have room for content in an option. | Only this one has an option that can be pressed, react to hover and be selected. Only Select.Item has an option that can hold a value and be disabled. |
