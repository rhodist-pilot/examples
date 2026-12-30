---
name: TabsList
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/tabs/components/tabs-list.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 64.49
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
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - TabList
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TabsList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["TabsList"]{1.0000, 1.0000, 0.3750, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: child, children, id, ref. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: child, children, id, ref. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title TabsList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabsList · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    TabList · headlessui/vue: [0.77, 0.82]
    TabsList · radix-ui/react-tabs: [0.55, 0.75]
    TabList · fixture/feature-vue-compound: [0.41, 0.97]
    TabNavList: [0.39, 0.57]
    TabList · acme/react: [0.38, 0.46]
    Separator · bits-ui: [0.32, 0.52]
    Separator · radix-ui/react-separator: [0.29, 0.89]
    ToolbarSeparator: [0.29, 0.63]
```

The most similar is TabList · @headlessui/vue. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabList · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tablist.md) | @headlessui/vue | Vue | 83.6 | Both are tab lists. Both have a tab list that can run in a set direction and show content. | Only this one can appear only sometimes, and has room for content in a tab list and room for content. |
| [TabsList · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabslist.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab lists. Both have a tab list that can run in a set direction and show content. | Only this one can appear only sometimes, and has room for content in a tab list. Only TabsList · @radix-ui/react-tabs can react to focus, take focus and be pressed. |
| [TabList · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tablist.md) | @fixture/feature-vue-compound | Vue | 93.8 | Both are tab lists. Both have a tab list that can show content, and have room for content in a tab list. | Only this one can appear only sometimes, has a tab list that can run in a set direction, and has room for content. Only TabList · @fixture/feature-vue-compound has a tab list that can carry a label. |
| [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) | @rc-component/tabs | React | 68.5 | Both are tab lists. Both can appear only sometimes and show content, and have a tab list that can run in a set direction. | Only this one has a tab list that can show content, and has room for content. Only TabNavList has a tab list that can respond to keys, and has a button that can carry a label and show content. |
| [TabList · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tablist.md) | @acme/react | React | 62.1 | Both are tab lists. Both have a tab list that can show content, and have room for content in a tab list. | Only this one can appear only sometimes, has a tab list that can run in a set direction, and has room for content. Only TabList · @acme/react has a tab list that can respond to keys and carry a label. |
| [Separator · bits-ui](bits-ui-separator.md) | bits-ui | Svelte | 65.5 | Both can run in a set direction, appear only sometimes and show content, and have room for content. | Only Separator · bits-ui can be hidden. Not found in Separator · bits-ui: what it is for. |
| [Separator · @radix-ui/react-separator](../rhodist-pilot-primitives/radix-ui-react-separator-separator.md) | @radix-ui/react-separator | React | 87.8 | Both can run in a set direction and show content. | Only this one can appear only sometimes, and has room for content in a tab list. Not found in Separator · @radix-ui/react-separator: what it is for. |
| [ToolbarSeparator](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbarseparator.md) | @radix-ui/react-toolbar | React | 72.4 | Both can run in a set direction and show content. | Only this one can appear only sometimes, and has room for content in a tab list. Not found in ToolbarSeparator: what it is for. |
