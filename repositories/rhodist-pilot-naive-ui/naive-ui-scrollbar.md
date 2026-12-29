---
name: Scrollbar
repository: rhodist-pilot/naive-ui
source: src/_internal/scrollbar/src/Scrollbar.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 60.64
findings:
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - style overrides
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Scrollbar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Scrollbar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Scrollbar"]{1.0000, 1.0000, 0.6152, 0.0714, 0.0000, 0.5000, 0.5833, 1.0000, 0.6364, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: duration, scrollable, xScrollable, trigger, useUnifiedContainer, triggerDisplayManually, container, content, containerClass, containerStyle, contentClass, contentStyle, horizontalRailStyle, verticalRailStyle, onScroll, onWheel, onResize, internalOnUpdateScrollLeft, internalHoistYRail, internalExposeWidthCssVar, yPlacement, xPlacement. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 139.8 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 47.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 93 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 947 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input count.** The component takes 22 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: trigger, container, content, containerStyle, contentClass, contentStyle, horizontalRailStyle, verticalRailStyle, onScroll, onWheel, onResize, internalOnUpdateScrollLeft, yPlacement, xPlacement. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["VResizeObserver"] --> c["Scrollbar"]
  c --> u0["BaseAnchor"]
  c --> u1["Body"]
  c --> u2["BodyWrapper"]
  c --> u3["Card"]
  c --> u4["CascaderSubmenu"]
  c --> u5["DrawerBodyWrapper"]
  c --> u6["DrawerContent"]
  c --> u7["DropdownMenu"]
  c --> u8["FilterMenu"]
  c --> u9["InfiniteScroll"]
  c --> u10["14 more"]
```

**Components built on Scrollbar**

- [BaseAnchor](naive-ui-baseanchor.md)
- [Body](naive-ui-body.md)
- [BodyWrapper](naive-ui-bodywrapper.md)
- [Card](naive-ui-card.md)
- [CascaderSubmenu](naive-ui-cascadersubmenu.md)
- [DrawerBodyWrapper](naive-ui-drawerbodywrapper.md)
- [DrawerContent](naive-ui-drawercontent.md)
- [DropdownMenu](naive-ui-dropdownmenu.md)
- [FilterMenu](naive-ui-filtermenu.md)
- [InfiniteScroll](naive-ui-infinitescroll.md)

<details>
<summary>14 more</summary>

- [Input](naive-ui-input.md)
- [LayoutSider](naive-ui-layoutsider.md)
- [Log](naive-ui-log.md)
- [Month](naive-ui-month.md)
- [Monthrange](naive-ui-monthrange.md)
- [NotificationContainer](naive-ui-notificationcontainer.md)
- [NScrollbar](naive-ui-nscrollbar.md)
- [Panel](naive-ui-panel.md)
- [SelectMenu](naive-ui-selectmenu.md)
- [Transfer](naive-ui-src-transfer-src-transfer-transfer.md)
- [TransferList · naive-ui](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md)
- [TransferList · naive-ui](naive-ui-src-transfer-src-transferlist-transferlist.md)
- [Tree](naive-ui-tree.md)
- [VirtualList](naive-ui-virtuallist.md)

</details>

## Similarity

```mermaid
quadrantChart
    title Scrollbar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Scrollbar: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseAnchor: [0.31, 0.59]
    InfiniteScroll: [0.31, 0.59]
    NotificationContainer: [0.31, 0.54]
    NScrollbar: [0.31, 0.53]
    XScrollbar: [0.31, 0.50]
    VirtualList: [0.31, 0.61]
    Log: [0.26, 0.59]
    DropdownMenu: [0.26, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseAnchor](naive-ui-baseanchor.md) | naive-ui | Vue | 66.3 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [InfiniteScroll](naive-ui-infinitescroll.md) | naive-ui | Vue | 65.9 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [NotificationContainer](naive-ui-notificationcontainer.md) | naive-ui | Vue | 63.1 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [NScrollbar](naive-ui-nscrollbar.md) | naive-ui | Vue | 62.7 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [XScrollbar](naive-ui-xscrollbar.md) | naive-ui | Vue | 60.6 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [VirtualList](naive-ui-virtuallist.md) | naive-ui | Vue | 67.2 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [Log](naive-ui-log.md) | naive-ui | Vue | 66.2 | Both can scroll, react to hover, be hidden and be pressed. | Only Log has an image that can carry a label, and has an icon that can draw a picture. Not found in either: what it is for. |
| [DropdownMenu](naive-ui-dropdownmenu.md) | naive-ui | Vue | 69.2 | Both can scroll, react to hover, be hidden and be pressed. | Only DropdownMenu can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
