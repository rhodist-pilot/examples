---
name: TabList
repository: rhodist-pilot/known-components
source: feature-vue-compound/src/Tabs/Tabs.ts
framework: Vue
written or installed: written
owner: none
score: 93.76
findings:
  - component description
  - edge case coverage
  - usage examples
  - visual regression baseline
very similar components: none
component version: 1.1.0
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
  curve c["TabList"]{1.0000, 1.0000, 1.0000, 0.7500, 0.7400, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 2 found. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title TabList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabList · fixture/feature-vue-compound: [0.93, 0.50] radius: 8, color: #1a7f37
    TabList · acme/react: [0.64, 0.03]
    TabsList · bits-ui: [0.41, 0.03]
    TabList · headlessui/vue: [0.38, 0.33]
    TabsList · radix-ui/react-tabs: [0.33, 0.25]
    TabNavList: [0.26, 0.08]
    WaTabGroup: [0.23, 0.19]
    CarouselDots: [0.22, 0.03]
    Avatar.User: [0.20, 0.27]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabList · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tablist.md) | @acme/react | React | 62.1 | Both are tab lists. Both have a tab list that can carry a label and show content, and have room for content in a tab list. | Only TabList · @acme/react has a tab list that can respond to keys. |
| [TabsList · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabslist.md) | bits-ui | Svelte | 64.5 | Both are tab lists. Both have a tab list that can show content, and have room for content in a tab list. | Only this one has a tab list that can carry a label. Only TabsList · bits-ui can appear only sometimes, has a tab list that can run in a set direction, and has room for content. |
| [TabList · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tablist.md) | @headlessui/vue | Vue | 83.6 | Both are tab lists. Both have a tab list that can show content. | Only this one has a tab list that can carry a label, and has room for content in a tab list. Only TabList · @headlessui/vue has a tab list that can run in a set direction. |
| [TabsList · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabslist.md) | @radix-ui/react-tabs | React | 78.8 | Both are tab lists. Both have a tab list that can show content. | Only this one has a tab list that can carry a label, and has room for content in a tab list. Only TabsList · @radix-ui/react-tabs can react to focus and take focus, and has a tab list that can run in a set direction. |
| [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) | @rc-component/tabs | React | 68.5 | Both are tab lists. Both can carry a label and show content, and have a tab list. | Only this one has a tab list that can carry a label and show content. Only TabNavList has a tab list that can respond to keys and run in a set direction, and has a button that can carry a label. |
| [WaTabGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-watabgroup.md) | @awesome.me/webawesome | Lit | 75.4 | Both have a tab list that can show content, and have room for content in a tab list. | Only this one has a tab list that can carry a label. Only WaTabGroup can react to focus, respond to keys and be pressed. Not found in WaTabGroup: what it is for. |
| [CarouselDots](../rhodist-pilot-naive-ui/naive-ui-carouseldots.md) | naive-ui | Vue | 65.4 | Both are tab lists. Both have a tab list. | Only this one has a tab list that can carry a label and show content, and has room for content in a tab list. Only CarouselDots has a button that can be selected, react to hover and respond to keys. |
| [Avatar.User](../rhodist-pilot-spark-web/spark-ui-components-avatar-user.md) | @spark-ui/components | React | 80.3 | Both can carry a label and show content. | Not found in Avatar.User: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
