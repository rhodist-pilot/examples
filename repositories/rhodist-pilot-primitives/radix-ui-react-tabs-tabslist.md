---
name: TabsList
repository: rhodist-pilot/primitives
source: packages/react/tabs/src/tabs.tsx
framework: React
written or installed: written
owner: none
score: 78.75
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TabsList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TabsList"]{1.0000, 1.0000, 0.9000, 0.0714, 0.7000, 0.6429, 0.9750, 1.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: loop, \_\_scopeTabs. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 8 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.div"] --> c["TabsList"]
  p1["RovingFocusGroup.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TabsList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabsList · radix-ui/react-tabs: [0.93, 0.50] radius: 8, color: #1a7f37
    TabList · headlessui/vue: [0.60, 0.58]
    TabsList · bits-ui: [0.55, 0.26]
    TabNavList: [0.40, 0.33]
    TabList · fixture/feature-vue-compound: [0.33, 0.75]
    TabList · acme/react: [0.31, 0.22]
    CarouselDots: [0.28, 0.28]
    SimpleTabs: [0.27, 0.17]
    TabsInDialog: [0.23, 0.11]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabList · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tablist.md) | @headlessui/vue | Vue | 83.6 | Both are tab lists. Both have a tab list that can run in a set direction and show content. | Only this one can react to focus, take focus and be pressed. |
| [TabsList · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabslist.md) | bits-ui | Svelte | 64.5 | Both are tab lists. Both have a tab list that can run in a set direction and show content. | Only this one can react to focus, take focus and be pressed. Only TabsList · bits-ui can appear only sometimes, and has room for content in a tab list. |
| [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) | @rc-component/tabs | React | 68.5 | Both are tab lists. Both can be pressed and show content, and have a tab list that can run in a set direction. | Only this one can react to focus and take focus, and has a tab list that can show content. Only TabNavList has a tab list that can respond to keys, has a button that can carry a label, and has a button in a tab list. |
| [TabList · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tablist.md) | @fixture/feature-vue-compound | Vue | 93.8 | Both are tab lists. Both have a tab list that can show content. | Only this one can react to focus and take focus, and has a tab list that can run in a set direction. Only TabList · @fixture/feature-vue-compound has a tab list that can carry a label, and has room for content in a tab list. |
| [TabList · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tablist.md) | @acme/react | React | 62.1 | Both are tab lists. Both have a tab list that can show content. | Only this one can react to focus and take focus, and has a tab list that can run in a set direction. Only TabList · @acme/react has a tab list that can respond to keys and carry a label, and has room for content in a tab list. |
| [CarouselDots](../rhodist-pilot-naive-ui/naive-ui-carouseldots.md) | naive-ui | Vue | 65.4 | Both are tab lists. Both can take focus and be pressed, and have a tab list. | Only this one can react to focus, and has a tab list that can run in a set direction and show content. Only CarouselDots has a button that can be selected, react to hover and respond to keys. |
| [SimpleTabs](../rhodist-pilot-headlessui/playground-vue-simpletabs.md) | playground-vue | Vue | 58.9 | Both can take focus and be pressed, and have a tab list that can run in a set direction and show content. | This one is a tab list and SimpleTabs is a button. Only this one can react to focus. Only SimpleTabs has a tab that can respond to keys, control another part and be disabled. |
| [TabsInDialog](../rhodist-pilot-headlessui/playground-vue-tabsindialog.md) | playground-vue | Vue | 55.2 | Both can take focus and be pressed, and have a tab list that can run in a set direction and show content. | This one is a tab list and TabsInDialog is a button. Only this one can react to focus. Only TabsInDialog has a tab that can respond to keys, control another part and be disabled. |
