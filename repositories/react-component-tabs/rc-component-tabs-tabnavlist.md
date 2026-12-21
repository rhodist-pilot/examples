---
name: TabNavList
repository: react-component/tabs
source: es/TabNavList/index.js
framework: React
written or installed: installed
author: yiminghe@gmail.com
score: 68.51
findings:
  - component description
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 2.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TabNavList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabNavList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TabNavList"]{1.0000, 1.0000, 0.7143, 0.0000, 0.4524, 0.6892, 1.0000, 0.0000, 0.0625, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, tabPosition, activeKey, rtl, animated, extra, editable, more, mobile, tabBarGutter, renderTabBar, className, style, locale, onTabClick, onTabScroll, children, getPopupContainer, popupClassName, indicator, classNames, styles. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 14 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 258.0 KB of code from outside its repository, most of it from @rc-component/trigger, @rc-component/menu, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 37988 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 62. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 519 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 6 errors. This does not affect the score. _Effort: medium._
  - `index.js:1`: '\_extends' is a function.
  - `index.js:455`: React Hook useEffect has a missing dependency: 'updateTabSizes'
  - `index.js:456`: React Hook useEffect has a complex expression in the dependency array.
  - `index.js:494`: React Hook useEffect has a missing dependency: 'scrollToTab'
  - `index.js:495`: React Hook useEffect has a complex expression in the dependency array.
  - `index.js:495`: React Hook useEffect has a complex expression in the dependency array.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 22 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AddButton"] --> c["TabNavList"]
  p1["ExtraContent"] --> c
  p2["OperationNode"] --> c
  p3["ResizeObserver"] --> c
  p4["TabNode"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TabNavList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabNavList: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsList · radix-ui/react-tabs: [0.40, 0.67]
    TabsList · bits-ui: [0.39, 0.43]
    TabList · headlessui/vue: [0.39, 0.75]
    TabList · acme/react: [0.38, 0.39]
    CarouselDots: [0.36, 0.45]
    PaginationPage: [0.28, 0.49]
    Notification: [0.27, 0.64]
    PurePanel: [0.27, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsList · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabslist.md) | @radix-ui/react-tabs | React | 78.8 | Both are tab lists. Both can be pressed and show content, and have a tab list that can run in a set direction. | Only this one has a tab list that can respond to keys, has a button that can carry a label, and has a button in a tab list. Only TabsList · @radix-ui/react-tabs can react to focus and take focus, and has a tab list that can show content. |
| [TabsList · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabslist.md) | bits-ui | Svelte | 64.5 | Both are tab lists. Both can appear only sometimes and show content, and have a tab list that can run in a set direction. | Only this one has a tab list that can respond to keys, and has a button that can carry a label and show content. Only TabsList · bits-ui has a tab list that can show content, and has room for content. |
| [TabList · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tablist.md) | @headlessui/vue | Vue | 83.6 | Both are tab lists. Both can show content, and have a tab list that can run in a set direction. | Only this one has a tab list that can respond to keys, and has a button that can carry a label and show content. Only TabList · @headlessui/vue has a tab list that can show content. |
| [TabList · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tablist.md) | @acme/react | React | 62.1 | Both are tab lists. Both can carry a label and show content, and have a tab list that can respond to keys. | Only this one has a tab list that can run in a set direction, and has a button that can carry a label and show content. Only TabList · @acme/react has a tab list that can carry a label and show content. |
| [CarouselDots](../rhodist-pilot-naive-ui/naive-ui-carouseldots.md) | naive-ui | Vue | 65.4 | Both are tab lists. Both can respond to keys, have a button that can be pressed, and have a button in a tab list and a tab list. | Only this one has a tab list that can respond to keys and run in a set direction, and has a button that can carry a label. Only CarouselDots has a button that can be selected, react to hover and respond to keys. |
| [PaginationPage](../rhodist-pilot-bits-ui/bits-ui-paginationpage.md) | bits-ui | Svelte | 68.0 | Both can respond to keys, and have a button that can carry a label, show content and be pressed. | This one is a tab list and PaginationPage is a button. Only this one has a tab list that can run in a set direction, and has a button in a tab list. Only PaginationPage has room for content in a button and room for content. |
| [Notification](../react-component-notification/rc-component-notification-notification.md) | @rc-component/notification | React | 76.7 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one has a tab list that can respond to keys and run in a set direction. Only Notification can react to hover. Not found in Notification: what it is for. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-message-purepanel-purepanel.md) | antd | React | 67.9 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one has a tab list that can respond to keys and run in a set direction. Only PurePanel can react to hover. Not found in PurePanel: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
