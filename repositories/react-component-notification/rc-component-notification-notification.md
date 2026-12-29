---
name: Notification
repository: react-component/notification
source: es/Notification.js
framework: React
written or installed: installed
author: yiminghe@gmail.com, skyking_H@hotmail.com, hust2012jiangkai@gmail.com
score: 76.66
findings:
  - component description
  - few inputs
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - semantic elements
  - simple functions
  - tree shakability
very similar components: none
component version: 2.1.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Notification

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Notification
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Notification"]{0.9211, 1.0000, 0.6607, 0.0000, 0.6667, 0.7750, 1.0000, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, style, classNames, styles, components, title, description, icon, actions, role, closable, offset, notificationIndex, stackInThreshold, props, duration, showProgress, times, hovering, pauseOnHover, onClick, onMouseEnter, onMouseLeave, onClose. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 12 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: title (slot), description (slot), icon (slot), actions (slot). Rename them to match. _Effort: large._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 28.3 KB of code from outside its repository, mostly from @rc-component/util, is-mobile, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 28 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Notification.js:1`: '\_extends' is a function.

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Progress"] --> c["Notification"]
  c --> u0["PurePanel · antd"]
  c --> u1["PurePanel · antd"]
```

**Components built on Notification**

- [PurePanel · antd](../rhodist-pilot-ant-design/antd-components-message-purepanel-purepanel.md)
- [PurePanel · antd](../rhodist-pilot-ant-design/antd-components-notification-purepanel-purepanel.md)

## Similarity

```mermaid
quadrantChart
    title Notification
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Notification: [0.93, 0.50] radius: 8, color: #1a7f37
    PurePanel · antd: [0.49, 0.35]
    PurePanel · antd: [0.49, 0.42]
    AddButton: [0.48, 0.43]
    PinInputTest: [0.48, 0.49]
    ToggleGroupMultiTest: [0.48, 0.40]
    ToggleGroupTest: [0.48, 0.40]
    Carousel.PageIndicator: [0.42, 0.61]
    ContextMenuForceMountTest: [0.40, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PurePanel · antd](../rhodist-pilot-ant-design/antd-components-message-purepanel-purepanel.md) | antd | React | 67.9 | Both can react to hover, and have a button that can carry a label, show content and be pressed. | Not found in either: what it is for. |
| [PurePanel · antd](../rhodist-pilot-ant-design/antd-components-notification-purepanel-purepanel.md) | antd | React | 71.8 | Both can react to hover, and have a button that can carry a label, show content and be pressed. | Not found in either: what it is for. |
| [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) | @rc-component/tabs | React | 72.6 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Not found in this one: what it is for. |
| [PinInputTest](../rhodist-pilot-bits-ui/tests-pininputtest.md) | tests | Svelte | 76.2 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Not found in this one: what it is for. |
| [ToggleGroupMultiTest](../rhodist-pilot-bits-ui/tests-togglegroupmultitest.md) | tests | Svelte | 70.7 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Not found in this one: what it is for. |
| [ToggleGroupTest](../rhodist-pilot-bits-ui/tests-togglegrouptest.md) | tests | Svelte | 70.7 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Not found in this one: what it is for. |
| [Carousel.PageIndicator](../rhodist-pilot-spark-web/spark-ui-components-carousel-pageindicator.md) | @spark-ui/components | React | 83.1 | Both have a button that can carry a label, show content and be pressed. | Only this one can react to hover and appear only sometimes. Only Carousel.PageIndicator has room for content in a button. Not found in this one: what it is for. |
| [ContextMenuForceMountTest](../rhodist-pilot-bits-ui/tests-contextmenuforcemounttest.md) | tests | Svelte | 75.6 | Both can appear only sometimes, and have a button that can carry a label, show content and be pressed. | Only this one can react to hover. Only ContextMenuForceMountTest has text that can show content, and has text in a main. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
