---
name: TabList
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/tabs/tabs.ts
framework: Vue
written or installed: written
owner: none
score: 83.62
findings:
  - component description
  - edge case coverage
  - input documentation
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - TabsList
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TabList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TabList"]{1.0000, 1.0000, 1.0000, 0.0714, 0.7400, 1.0000, 0.7078, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Code Quality

- **Complexity.** One function has 32 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 452 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 29.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["TabList"] --> u0["SimpleTabs"]
  c --> u1["Tabs"]
  c --> u2["TabsInDialog"]
```

**Components built on TabList**

- [SimpleTabs](playground-vue-simpletabs.md)
- [Tabs](playground-vue-tabs.md)
- [TabsInDialog](playground-vue-tabsindialog.md)

## Similarity

```mermaid
quadrantChart
    title TabList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabList · headlessui/vue: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsList · bits-ui: [0.77, 0.18]
    TabsList · radix-ui/react-tabs: [0.60, 0.43]
    TabNavList: [0.39, 0.25]
    TabList · fixture/feature-vue-compound: [0.38, 0.67]
    TabList · acme/react: [0.34, 0.14]
    Separator: [0.32, 0.57]
    ToolbarSeparator: [0.32, 0.31]
    CarouselDots: [0.23, 0.20]
```

The most similar is TabsList · bits-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsList · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabslist.md) | bits-ui | Svelte | 64.5 | Both are tab lists. Both have a tab list that can run in a set direction and show content. | Only TabsList · bits-ui can appear only sometimes, and has room for content in a tab list and room for content. |
| [TabsList · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabslist.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab lists. Both have a tab list that can run in a set direction and show content. | Only TabsList · @radix-ui/react-tabs can react to focus, take focus and be pressed. |
| [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) | @rc-component/tabs | React | 68.5 | Both are tab lists. Both can show content, and have a tab list that can run in a set direction. | Only this one has a tab list that can show content. Only TabNavList has a tab list that can respond to keys, and has a button that can carry a label and show content. |
| [TabList · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tablist.md) | @fixture/feature-vue-compound | Vue | 93.8 | Both are tab lists. Both have a tab list that can show content. | Only this one has a tab list that can run in a set direction. Only TabList · @fixture/feature-vue-compound has a tab list that can carry a label, and has room for content in a tab list. |
| [TabList · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tablist.md) | @acme/react | React | 62.1 | Both are tab lists. Both have a tab list that can show content. | Only this one has a tab list that can run in a set direction. Only TabList · @acme/react has a tab list that can respond to keys and carry a label, and has room for content in a tab list. |
| [Separator](../rhodist-pilot-primitives/radix-ui-react-separator-separator.md) | @radix-ui/react-separator | React | 87.8 | Both can run in a set direction and show content. | Not found in Separator: what it is for. |
| [ToolbarSeparator](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbarseparator.md) | @radix-ui/react-toolbar | React | 72.4 | Both can run in a set direction and show content. | Not found in ToolbarSeparator: what it is for. |
| [CarouselDots](../rhodist-pilot-naive-ui/naive-ui-carouseldots.md) | naive-ui | Vue | 65.4 | Both are tab lists. Both have a tab list. | Only this one has a tab list that can run in a set direction and show content. Only CarouselDots has a button that can be selected, react to hover and respond to keys. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
