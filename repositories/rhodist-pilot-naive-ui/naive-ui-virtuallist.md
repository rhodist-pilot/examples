---
name: VirtualList
repository: rhodist-pilot/naive-ui
source: src/virtual-list/src/VirtualList.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 67.15
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# VirtualList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title VirtualList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["VirtualList"]{1.0000, 0.6750, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.8000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: scrollbarProps, items, itemSize, itemResizable, itemsStyle, visibleItemsTag, visibleItemsProps, ignoreItemResize, onScroll, onWheel, onResize, defaultScrollKey, defaultScrollIndex, keyField, paddingTop, paddingBottom. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 166.2 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 50410 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: scrollbarProps, items, itemsStyle, visibleItemsTag, onScroll, onWheel, onResize, defaultScrollKey, paddingTop, paddingBottom. _Effort: medium._
- **Input count.** The component takes 16 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NxScrollbar"] --> c["VirtualList"]
  p1["VVirtualList"] --> c
```

## Similarity

```mermaid
quadrantChart
    title VirtualList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    VirtualList: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseAnchor: [0.31, 0.49]
    InfiniteScroll: [0.31, 0.48]
    NotificationContainer: [0.31, 0.43]
    NScrollbar: [0.31, 0.43]
    Scrollbar: [0.31, 0.39]
    XScrollbar: [0.31, 0.39]
    Log: [0.26, 0.48]
    List: [0.26, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseAnchor](naive-ui-baseanchor.md) | naive-ui | Vue | 66.3 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [InfiniteScroll](naive-ui-infinitescroll.md) | naive-ui | Vue | 65.9 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [NotificationContainer](naive-ui-notificationcontainer.md) | naive-ui | Vue | 63.1 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [NScrollbar](naive-ui-nscrollbar.md) | naive-ui | Vue | 62.7 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [Scrollbar](naive-ui-scrollbar.md) | naive-ui | Vue | 60.6 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [XScrollbar](naive-ui-xscrollbar.md) | naive-ui | Vue | 60.6 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [Log](naive-ui-log.md) | naive-ui | Vue | 66.2 | Both can scroll, react to hover, be hidden and be pressed. | Only Log has an image that can carry a label, and has an icon that can draw a picture. Not found in either: what it is for. |
| [List](../react-component-virtual-list/rc-component-virtual-list-list.md) | @rc-component/virtual-list | React | 72.3 | Both can scroll, react to hover, be pressed and appear only sometimes. | Only this one can be hidden. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
