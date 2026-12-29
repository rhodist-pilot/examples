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
rhodist version: source-104857db1256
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 17.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: disabled, children, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `SelectPlaceholder.tsx:23`: React Hook useEffect has a missing dependency: 'setPlaceholder'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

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
    SelectItem · radix-ui/react-select: [0.34, 0.38]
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
| [SelectItem · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectitem.md) | @radix-ui/react-select | React | 72.8 | Both are options. Both have an option that can be disabled and show content. | Only this one has an option that can hold a value, and has room for content in an option. Only SelectItem · @radix-ui/react-select has an option that can carry a label, respond to keys and react to focus. |
| [SelectItem · @base-ui/react](../mui-base-ui/base-ui-react-selectitem.md) | @base-ui/react | React | 83.4 | Both are options. Both have an option that can show content. | Only this one has an option that can hold a value and be disabled, and has room for content in an option. Only SelectItem · @base-ui/react has an option that can respond to keys, take focus and be pressed. |
