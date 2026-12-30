---
name: CommandLinkItem
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/command/components/command-link-item.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 69.27
findings:
  - component description
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CommandLinkItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CommandLinkItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["CommandLinkItem"]{1.0000, 1.0000, 0.8036, 0.2302, 0.0000, 0.7857, 0.9167, 1.0000, 0.0000, 0.3334, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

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

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title CommandLinkItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CommandLinkItem: [0.93, 0.50] radius: 8, color: #1a7f37
    CommandItem: [0.74, 0.50]
    SelectItem · bits-ui: [0.62, 0.56]
    WaOption: [0.55, 0.58]
    ComboboxOption: [0.50, 0.63]
    ListboxOption: [0.50, 0.68]
    SelectItem · base-ui/react: [0.40, 0.74]
    SelectItem · radix-ui/react-select: [0.38, 0.56]
    Select.Item: [0.29, 0.68]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CommandItem](bits-ui-commanditem.md) | bits-ui | Svelte | 69.3 | Both have an option that can be pressed, react to hover, be disabled and be selected. | Not found in either: what it is for. |
| [SelectItem · bits-ui](bits-ui-selectitem.md) | bits-ui | Svelte | 73.1 | Both have an option that can be pressed, react to hover, be selected and show content. | Only this one has an option that can be disabled. Not found in this one: what it is for. |
| [WaOption](../rhodist-pilot-webawesome/awesome-me-webawesome-waoption.md) | @awesome.me/webawesome | Lit | 74.0 | Both have an option that can react to hover, be disabled, be selected and show content. | Only this one has an option that can be pressed, and has room for content. Only WaOption has text that can be hidden. Not found in this one: what it is for. |
| [ComboboxOption](../rhodist-pilot-headlessui/headlessui-vue-comboboxoption.md) | @headlessui/vue | Vue | 77.3 | Both have an option that can be pressed, react to hover, be disabled and be selected. | Only this one can appear only sometimes, and has room for content in an option and room for content. Only ComboboxOption has an option that can react to focus and take focus. Not found in this one: what it is for. |
| [ListboxOption](../rhodist-pilot-headlessui/headlessui-vue-listboxoption.md) | @headlessui/vue | Vue | 80.2 | Both have an option that can be pressed, react to hover, be disabled and be selected. | Only this one can appear only sometimes, and has room for content in an option and room for content. Only ListboxOption has an option that can react to focus and take focus. Not found in this one: what it is for. |
| [SelectItem · @base-ui/react](../mui-base-ui/base-ui-react-selectitem.md) | @base-ui/react | React | 83.4 | Both have an option that can be pressed, react to hover, be selected and show content. | Only this one can appear only sometimes, has an option that can be disabled, and has room for content in an option. Only SelectItem · @base-ui/react has an option that can respond to keys and take focus. Not found in this one: what it is for. |
| [SelectItem · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectitem.md) | @radix-ui/react-select | React | 72.8 | Both have an option that can be pressed, react to hover, be disabled and be selected. | Only this one can appear only sometimes, and has room for content in an option and room for content. Only SelectItem · @radix-ui/react-select has an option that can carry a label, respond to keys and react to focus. Not found in this one: what it is for. |
| [Select.Item](../rhodist-pilot-spark-web/spark-ui-components-select-item.md) | @spark-ui/components | React | 80.0 | Both have an option that can be disabled and show content, and have room for content in an option. | Only this one has an option that can be pressed, react to hover and be selected. Only Select.Item has an option that can hold a value. Not found in this one: what it is for. |
