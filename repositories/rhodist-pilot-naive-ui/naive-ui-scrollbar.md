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
rhodist version: source-28849daf2d67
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

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: duration, scrollable, xScrollable, trigger, useUnifiedContainer, triggerDisplayManually, container, content, containerClass, containerStyle, contentClass, contentStyle, horizontalRailStyle, verticalRailStyle, onScroll, onWheel, onResize, internalOnUpdateScrollLeft, internalHoistYRail, internalExposeWidthCssVar, yPlacement, xPlacement. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 139.8 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 46988 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 93. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 947 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Input count.** The component takes 22 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: trigger, container, content, containerStyle, contentClass, contentStyle, horizontalRailStyle, verticalRailStyle, onScroll, onWheel, onResize, internalOnUpdateScrollLeft, yPlacement, xPlacement. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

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
