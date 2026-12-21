---
name: Select.Placeholder
repository: rhodist-pilot/spark-web
source: packages/components/src/select/SelectPlaceholder.tsx
framework: React
written or installed: written
owner: none
score: 79.97
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - style overrides
  - tree shakability
  - visual regression baseline
very similar components:
  - Select.Item
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Select.Placeholder

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Select.Placeholder
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Select.Placeholder"]{1.0000, 0.9167, 0.5625, 0.7000, 0.1667, 1.0000, 0.8819, 1.0000, 0.5000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 17402 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, children, ref. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `SelectPlaceholder.tsx:23`: React Hook useEffect has a missing dependency: 'setPlaceholder'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Select.Placeholder"] --> u0["A11ySelect"]
```

**Components built on Select.Placeholder**

- [A11ySelect](spark-a11yselect.md)

## Similarity

```mermaid
quadrantChart
    title Select.Placeholder
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Select.Placeholder: [0.93, 0.50] radius: 8, color: #1a7f37
    Select.Item: [0.88, 0.50]
    WaOption: [0.46, 0.40]
    CarouselItem: [0.38, 0.44]
    ComboboxOption: [0.37, 0.46]
    ListboxOption: [0.37, 0.50]
    SelectItem · bits-ui: [0.35, 0.39]
    SelectItem · radix-ui/react-select: [0.34, 0.36]
    SelectItem · base-ui/react: [0.29, 0.56]
```

The most similar is Select.Item. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Select.Item](spark-ui-components-select-item.md) | @spark-ui/components | React | 80.0 | Both are options. Both have an option that can hold a value, be disabled and show content, and have room for content in an option. | — |
| [WaOption](../rhodist-pilot-webawesome/awesome-me-webawesome-waoption.md) | @awesome.me/webawesome | Lit | 74.0 | Both are options. Both have an option that can be disabled and show content, and have room for content in an option. | Only this one has an option that can hold a value. Only WaOption has an option that can react to hover and be selected, and has text that can be hidden. |
| [CarouselItem](../rhodist-pilot-naive-ui/naive-ui-carouselitem.md) | naive-ui | Vue | 76.4 | Both are options. Both have an option that can show content, and have room for content in an option. | Only this one has an option that can hold a value and be disabled. Only CarouselItem has an option that can be hidden and take focus. |
| [ComboboxOption](../rhodist-pilot-headlessui/headlessui-vue-comboboxoption.md) | @headlessui/vue | Vue | 77.3 | Both are options. Both have an option that can be disabled and show content. | Only this one has an option that can hold a value, and has room for content in an option. Only ComboboxOption has an option that can react to focus, take focus and be pressed. |
| [ListboxOption](../rhodist-pilot-headlessui/headlessui-vue-listboxoption.md) | @headlessui/vue | Vue | 80.2 | Both are options. Both have an option that can be disabled and show content. | Only this one has an option that can hold a value, and has room for content in an option. Only ListboxOption has an option that can react to focus, take focus and be pressed. |
| [SelectItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selectitem.md) | bits-ui | Svelte | 73.1 | Both are options. Both have an option that can show content, and have room for content in an option. | Only this one has an option that can hold a value and be disabled. Only SelectItem · bits-ui has an option that can be pressed, react to hover and be selected. |
| [SelectItem · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectitem.md) | @radix-ui/react-select | React | 71.5 | Both are options. Both have an option that can be disabled and show content. | Only this one has an option that can hold a value, and has room for content in an option. Only SelectItem · @radix-ui/react-select has an option that can carry a label, respond to keys and react to focus. |
| [SelectItem · @base-ui/react](../mui-base-ui/base-ui-react-selectitem.md) | @base-ui/react | React | 83.4 | Both are options. Both have an option that can show content. | Only this one has an option that can hold a value and be disabled, and has room for content in an option. Only SelectItem · @base-ui/react has an option that can respond to keys, take focus and be pressed. |
