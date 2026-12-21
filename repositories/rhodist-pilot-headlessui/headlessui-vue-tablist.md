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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 32. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 452 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 29122 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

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
    TabsList · radix-ui/react-tabs: [0.60, 0.42]
    TabNavList: [0.39, 0.25]
    TabList · fixture/feature-vue-compound: [0.38, 0.67]
    TabList · acme/react: [0.34, 0.14]
    Separator: [0.32, 0.55]
    ToolbarSeparator: [0.32, 0.31]
    CarouselDots: [0.23, 0.20]
```

The most similar is TabsList · bits-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsList · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabslist.md) | bits-ui | Svelte | 64.5 | Both are tab lists. Both have a tab list that can run in a set direction and show content. | Only TabsList · bits-ui can appear only sometimes, and has room for content in a tab list and room for content. |
| [TabsList · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabslist.md) | @radix-ui/react-tabs | React | 78.8 | Both are tab lists. Both have a tab list that can run in a set direction and show content. | Only TabsList · @radix-ui/react-tabs can react to focus, take focus and be pressed. |
| [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) | @rc-component/tabs | React | 68.5 | Both are tab lists. Both can show content, and have a tab list that can run in a set direction. | Only this one has a tab list that can show content. Only TabNavList has a tab list that can respond to keys, and has a button that can carry a label and show content. |
| [TabList · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tablist.md) | @fixture/feature-vue-compound | Vue | 93.8 | Both are tab lists. Both have a tab list that can show content. | Only this one has a tab list that can run in a set direction. Only TabList · @fixture/feature-vue-compound has a tab list that can carry a label, and has room for content in a tab list. |
| [TabList · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tablist.md) | @acme/react | React | 62.1 | Both are tab lists. Both have a tab list that can show content. | Only this one has a tab list that can run in a set direction. Only TabList · @acme/react has a tab list that can respond to keys and carry a label, and has room for content in a tab list. |
| [Separator](../rhodist-pilot-primitives/radix-ui-react-separator-separator.md) | @radix-ui/react-separator | React | 86.9 | Both can run in a set direction and show content. | Not found in Separator: what it is for. |
| [ToolbarSeparator](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbarseparator.md) | @radix-ui/react-toolbar | React | 72.4 | Both can run in a set direction and show content. | Not found in ToolbarSeparator: what it is for. |
| [CarouselDots](../rhodist-pilot-naive-ui/naive-ui-carouseldots.md) | naive-ui | Vue | 65.4 | Both are tab lists. Both have a tab list. | Only this one has a tab list that can run in a set direction and show content. Only CarouselDots has a button that can be selected, react to hover and respond to keys. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
