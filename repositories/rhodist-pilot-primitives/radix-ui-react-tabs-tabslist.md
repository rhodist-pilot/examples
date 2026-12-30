---
name: TabsList
repository: rhodist-pilot/primitives
source: packages/react/tabs/src/tabs.tsx
framework: React
written or installed: written
owner: none
score: 79.59
findings:
  - component description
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
rhodist version: source-253f0ffe9790
---

# TabsList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TabsList"]{1.0000, 1.0000, 0.9000, 0.0714, 0.7000, 0.6429, 0.9750, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: loop, \_\_scopeTabs. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 8 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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
    TabList · headlessui/vue: [0.60, 0.57]
    TabsList · bits-ui: [0.55, 0.25]
    TabNavList: [0.40, 0.32]
    TabList · fixture/feature-vue-compound: [0.33, 0.74]
    TabList · acme/react: [0.31, 0.21]
    CarouselDots: [0.28, 0.26]
    SimpleTabs: [0.27, 0.16]
    TabsInDialog: [0.23, 0.09]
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
