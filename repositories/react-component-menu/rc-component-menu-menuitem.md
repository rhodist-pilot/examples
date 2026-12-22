---
name: MenuItem
repository: react-component/menu
source: es/MenuItem.js
framework: React
written or installed: installed
author: yiminghe@gmail.com, hualei5280@gmail.com
score: 77.96
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - tree shakability
very similar components:
  - Menu.Item
component version: 1.6.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# MenuItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MenuItem"]{1.0000, 1.0000, 0.7714, 0.0000, 0.5238, 0.9000, 1.0000, 1.0000, 0.2143, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, eventKey, warnKey, attribute, itemData, type, disabled, itemIcon, extra, onMouseEnter, onMouseLeave, onClick, style, className. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 11 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 71.9 KB of code from outside its repository, most of it from @rc-component/util, @rc-component/overflow, react-is. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: extra (slot). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 18. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `MenuItem.js:1`: '\_extends' is a function.
  - `MenuItem.js:206`: React Hook useEffect has missing dependencies: 'measure', and 'eventKey'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Icon"] --> c["MenuItem"]
  p1["InternalMenuItem"] --> c
  p2["LegacyMenuItem"] --> c
  p3["Overflow.Item"] --> c
  c --> u0["Menu.Item"]
```

**Components built on MenuItem**

- [Menu.Item](../rhodist-pilot-ant-design/antd-menu-item.md)

## Similarity

```mermaid
quadrantChart
    title MenuItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuItem: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu.Item: [0.80, 0.45]
    Toast · radix-ui/react-toast: [0.47, 0.39]
    NzPaginationItem: [0.35, 0.50]
    Breadcrumb.Item: [0.34, 0.47]
    NavigationMenuItem · base-ui/react: [0.34, 0.56]
    NavigationMenuItem · radix-ui/react-navigation-menu: [0.34, 0.32]
    Toast · svelte-sonner: [0.31, 0.36]
    NavigationMenuItem · bits-ui: [0.30, 0.35]
```

The most similar is Menu.Item. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Menu.Item](../rhodist-pilot-ant-design/antd-menu-item.md) | antd | React | 74.8 | Both are list items. Both have a list item that can react to focus, respond to keys, take focus and be disabled. | Only Menu.Item has text that can show content, and has room for content in text. |
| [Toast · @radix-ui/react-toast](../rhodist-pilot-primitives/radix-ui-react-toast-toast.md) | @radix-ui/react-toast | React | 71.5 | Both are list items. Both have a list item that can respond to keys, take focus, be pressed and show content. | Only this one has a list item that can react to focus and be disabled. Only Toast · @radix-ui/react-toast can appear elsewhere on the page, has a list item that can react to hover, and has a status that can show content. |
| [NzPaginationItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both are list items. Both can be disabled, and have a list item that can be pressed and show content. | Only this one has a list item that can react to focus, respond to keys and take focus. Only NzPaginationItem has a list item that can carry a label, and has a button that can carry a label and be disabled. |
| [Breadcrumb.Item](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-item.md) | @spark-ui/components | React | 76.3 | Both are list items. Both have a list item that can show content. | Only this one has a list item that can react to focus, respond to keys and take focus. |
| [NavigationMenuItem · @base-ui/react](../mui-base-ui/base-ui-react-navigationmenuitem.md) | @base-ui/react | React | 81.4 | Both are list items. Both have a list item that can show content. | Only this one has a list item that can react to focus, respond to keys and take focus. |
| [NavigationMenuItem · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenuitem.md) | @radix-ui/react-navigation-menu | React | 66.9 | Both are list items. Both have a list item that can show content. | Only this one has a list item that can react to focus, respond to keys and take focus. Only NavigationMenuItem · @radix-ui/react-navigation-menu can appear elsewhere on the page. |
| [Toast · svelte-sonner](../wobsoriano-svelte-sonner/svelte-sonner-toast.md) | svelte-sonner | Svelte | 69.7 | Both are list items. Both can appear only sometimes, and have a list item that can take focus and be pressed. | Only this one has a list item that can react to focus, respond to keys and be disabled. Only Toast · svelte-sonner has a list item that can announce changes, take drag and drop and react to hover. |
| [NavigationMenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both are list items. Both can appear only sometimes, and have a list item that can show content. | Only this one has a list item that can react to focus, respond to keys and take focus. Only NavigationMenuItem · bits-ui has room for content in a list item and room for content. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
