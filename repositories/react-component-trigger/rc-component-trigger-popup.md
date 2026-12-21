---
name: Popup
repository: react-component/trigger
source: es/Popup/index.js
framework: React
written or installed: installed
owner: none
score: 63.07
findings:
  - component description
  - controlled uncontrolled support
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - keyboard operability
  - null tolerance
  - semantic elements
  - simple functions
  - tree shakability
very similar components: none
component version: 3.10.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Popup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Popup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Popup"]{0.3333, 1.0000, 0.6146, 0.0146, 0.5238, 0.8125, 1.0000, 1.0000, 0.2400, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onEsc, prefixCls, className, style, popup, target, onMouseEnter, onMouseLeave, onPointerEnter, onPointerDownCapture, zIndex, mask, onVisibleChanged, align, arrow, arrowPos, open, fresh, onClick, motion, maskMotion, forceRender, getPopupContainer, autoDestroy, portal, children, ready, offsetX, offsetY, offsetR, offsetB, onAlign, onPrepare, stretch, targetWidth, targetHeight, onResize, mobile. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 19 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 75.5 KB of code from outside its repository, most of it from @rc-component/motion, @rc-component/util, react-is. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 39 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: portal (slot). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 25. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `index.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  p0["Arrow"] --> c["Popup"]
  p1["CSSMotion"] --> c
  p2["Mask"] --> c
  p3["PopupContent"] --> c
  p4["ResizeObserver"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Popup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Popup: [0.93, 0.50] radius: 8, color: #1a7f37
    Mermaid: [0.32, 0.67]
    App: [0.32, 0.36]
    RatingGroupItem: [0.31, 0.62]
    ContextMenuTrigger: [0.30, 0.70]
    Group: [0.29, 0.70]
    Transfer.List: [0.29, 0.70]
    Cell: [0.27, 0.52]
    Ellipsis: [0.27, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Mermaid](../ant-design-x/ant-design-x-mermaid.md) | @ant-design/x | React | 73.3 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) | playground-react | React | 54.9 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Only App has text that can show content. Not found in either: what it is for. |
| [RatingGroupItem](../rhodist-pilot-bits-ui/bits-ui-ratinggroupitem.md) | bits-ui | Svelte | 70.2 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 75.1 | Both can react to hover, be pressed, appear only sometimes and show content. | Only this one has room for content. Only ContextMenuTrigger has text that can show content. Not found in either: what it is for. |
| [Group](../rhodist-pilot-ant-design/antd-components-checkbox-group-group.md) | antd | React | 75.3 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Only Group has text that can show content, and has room for content in text. Not found in either: what it is for. |
| [Transfer.List](../rhodist-pilot-ant-design/antd-transfer-list.md) | antd | React | 74.9 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Only Transfer.List has text that can show content, and has room for content in text. Not found in either: what it is for. |
| [Cell](../rhodist-pilot-naive-ui/naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Only Cell can appear elsewhere on the page, and has text that can show content. Not found in this one: what it is for. |
| [Ellipsis](../rhodist-pilot-naive-ui/naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Only Ellipsis can appear elsewhere on the page, and has text that can show content. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
