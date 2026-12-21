---
name: CarouselItem
repository: rhodist-pilot/naive-ui
source: src/carousel/src/CarouselItem.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 76.37
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# CarouselItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CarouselItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CarouselItem"]{1.0000, 1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 25.9 KB of code from outside its repository, most of it from lodash-es. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CarouselItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CarouselItem: [0.93, 0.50] radius: 8, color: #1a7f37
    WaOption: [0.38, 0.46]
    SelectItem · base-ui/react: [0.38, 0.62]
    Select.Item: [0.38, 0.56]
    Select.Placeholder: [0.38, 0.56]
    ComboboxOption: [0.37, 0.52]
    ListboxOption: [0.37, 0.56]
    SelectItem · bits-ui: [0.35, 0.45]
    SelectItem · radix-ui/react-select: [0.34, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaOption](../rhodist-pilot-webawesome/awesome-me-webawesome-waoption.md) | @awesome.me/webawesome | Lit | 74.0 | Both are options. Both can be hidden, have an option that can show content, and have room for content in an option. | Only this one has an option that can be hidden and take focus. Only WaOption has an option that can react to hover, be disabled and be selected. |
| [SelectItem · @base-ui/react](../mui-base-ui/base-ui-react-selectitem.md) | @base-ui/react | React | 83.4 | Both are options. Both have an option that can take focus and show content. | Only this one has an option that can be hidden, and has room for content in an option. Only SelectItem · @base-ui/react has an option that can respond to keys, be pressed and react to hover. |
| [Select.Item](../rhodist-pilot-spark-web/spark-ui-components-select-item.md) | @spark-ui/components | React | 80.0 | Both are options. Both have an option that can show content, and have room for content in an option. | Only this one has an option that can be hidden and take focus. Only Select.Item has an option that can hold a value and be disabled. |
| [Select.Placeholder](../rhodist-pilot-spark-web/spark-ui-components-select-placeholder.md) | @spark-ui/components | React | 80.0 | Both are options. Both have an option that can show content, and have room for content in an option. | Only this one has an option that can be hidden and take focus. Only Select.Placeholder has an option that can hold a value and be disabled. |
| [ComboboxOption](../rhodist-pilot-headlessui/headlessui-vue-comboboxoption.md) | @headlessui/vue | Vue | 77.3 | Both are options. Both have an option that can take focus and show content. | Only this one has an option that can be hidden, and has room for content in an option. Only ComboboxOption has an option that can react to focus, be pressed and react to hover. |
| [ListboxOption](../rhodist-pilot-headlessui/headlessui-vue-listboxoption.md) | @headlessui/vue | Vue | 80.2 | Both are options. Both have an option that can take focus and show content. | Only this one has an option that can be hidden, and has room for content in an option. Only ListboxOption has an option that can react to focus, be pressed and react to hover. |
| [SelectItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selectitem.md) | bits-ui | Svelte | 73.1 | Both are options. Both have an option that can show content, and have room for content in an option. | Only this one has an option that can be hidden and take focus. Only SelectItem · bits-ui has an option that can be pressed, react to hover and be selected. |
| [SelectItem · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectitem.md) | @radix-ui/react-select | React | 71.5 | Both are options. Both have an option that can take focus and show content. | Only this one has an option that can be hidden, and has room for content in an option. Only SelectItem · @radix-ui/react-select has an option that can carry a label, respond to keys and react to focus. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
