---
name: InfiniteScroll
repository: ankeetmaini/react-infinite-scroll-component
source: src/index.tsx
framework: React
written or installed: installed
author: ankeet.maini@gmail.com
score: 64
findings:
  - boolean input hygiene
  - component description
  - element access
  - few inputs
  - input defaults
  - input naming
  - null tolerance
  - semantic elements
  - simple functions
  - translatable text
very similar components: none
component version: 7.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# InfiniteScroll

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title InfiniteScroll
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["InfiniteScroll"]{0.0000, 1.0000, 0.4796, 0.5714, 1.0000, 0.7500, 1.0000, 0.6667, 0.4444, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 10 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 23 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: loader (slot), endMessage (slot), pullDownToRefreshContent (slot), releaseToRefreshContent (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: hasMore / hasChildren. Combine them into a single input that lists the options. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 57 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `index.tsx:208`: React Hook useEffect has missing dependencies: 'dataLength', 'initialScrollY', 'height', 'refreshFunction', 'getScrollableNode', and 'pullDownToRefresh'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title InfiniteScroll
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    InfiniteScroll: [0.93, 0.50] radius: 8, color: #1a7f37
    FilterDropdown: [0.26, 0.31]
    NavigationMenuTest: [0.25, 0.62]
    ContextMenuTrigger: [0.19, 0.54]
    ToastViewport: [0.19, 0.55]
    NzPageHeader: [0.18, 0.59]
    NavigationMenuPopup: [0.18, 0.77]
    ScrollingList: [0.18, 0.84]
    DialogShadowFieldTest: [0.17, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FilterDropdown](../rhodist-pilot-ant-design/antd-filterdropdown.md) | antd | React | 52.5 | Both can take focus, appear only sometimes and show content. | Not found in either: what it is for. |
| [NavigationMenuTest](../rhodist-pilot-bits-ui/tests-navigationmenutest.md) | tests | Svelte | 71.1 | Both can take focus and appear only sometimes. | Only this one can show content. Only NavigationMenuTest has a button in a main. Not found in this one: what it is for. |
| [ContextMenuTrigger](../rhodist-pilot-bits-ui/bits-ui-contextmenutrigger.md) | bits-ui | Svelte | 66.1 | Both can take focus, appear only sometimes and show content. | Not found in either: what it is for. |
| [ToastViewport](../rhodist-pilot-primitives/radix-ui-react-toast-toastviewport.md) | @radix-ui/react-toast | React | 66.8 | Both can take focus, appear only sometimes and show content. | Only ToastViewport can appear elsewhere on the page. Not found in this one: what it is for. |
| [NzPageHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both can take focus, appear only sometimes and show content. | Only NzPageHeader can be pressed. Not found in either: what it is for. |
| [NavigationMenuPopup](../mui-base-ui/base-ui-react-navigationmenupopup.md) | @base-ui/react | React | 80.3 | Both can take focus and show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [ScrollingList](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist.md) | @spark-ui/components | React | 84.4 | Both can take focus and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [DialogShadowFieldTest](../rhodist-pilot-bits-ui/tests-dialogshadowfieldtest.md) | tests | Svelte | 74.1 | Both can take focus. | Only this one can appear only sometimes and show content. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
