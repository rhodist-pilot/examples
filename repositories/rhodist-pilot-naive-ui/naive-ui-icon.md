---
name: Icon
repository: rhodist-pilot/naive-ui
source: src/_internal/icon/src/Icon.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 66.29
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - semantic elements
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Icon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Icon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Icon"]{0.5000, 1.0000, 0.8929, 0.0714, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: role, ariaLabel, ariaDisabled, ariaHidden, clsPrefix, onClick, onMousedown, onMouseup. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 20.2 KB of code from outside its repository, most of it from css-render, @css-render/plugin-bem, @emotion/hash. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: onClick, onMousedown, onMouseup. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Icon"] --> u0["Alert"]
  c --> u1["BackTop"]
  c --> u2["Calendar"]
  c --> u3["CascaderOption"]
  c --> u4["Circle"]
  c --> u5["Clear"]
  c --> u6["Close"]
  c --> u7["CollapseItem"]
  c --> u8["DatePicker"]
  c --> u9["DynamicInput"]
  c --> u10["31 more"]
```

**Components built on Icon**

- [Alert](naive-ui-alert.md)
- [BackTop](naive-ui-backtop.md)
- [Calendar](naive-ui-calendar.md)
- [CascaderOption](naive-ui-cascaderoption.md)
- [Circle](naive-ui-circle.md)
- [Clear](naive-ui-clear.md)
- [Close](naive-ui-close.md)
- [CollapseItem](naive-ui-collapseitem.md)
- [DatePicker](naive-ui-datepicker.md)
- [DynamicInput](naive-ui-dynamicinput.md)

<details>
<summary>31 more</summary>

- [DynamicTags](naive-ui-dynamictags.md)
- [Empty](naive-ui-src-empty-src-empty-empty.md)
- [ExpandTrigger](naive-ui-expandtrigger.md)
- [FilterButton](naive-ui-filterbutton.md)
- [FloatButton](naive-ui-floatbutton.md)
- [ImagePreview](naive-ui-imagepreview.md)
- [Input](naive-ui-input.md)
- [InputNumber](naive-ui-inputnumber.md)
- [Line](naive-ui-line.md)
- [MenuOptionContent](naive-ui-menuoptioncontent.md)
- [NDialog](naive-ui-ndialog.md)
- [Notification](naive-ui-notification.md)
- [PageHeader](naive-ui-pageheader.md)
- [Pagination](naive-ui-pagination.md)
- [PopconfirmPanel](naive-ui-popconfirmpanel.md)
- [Result](naive-ui-result.md)
- [SelectionMenu](naive-ui-selectionmenu.md)
- [SelectOption](naive-ui-selectoption.md)
- [SortButton](naive-ui-sortbutton.md)
- [Step](naive-ui-step.md)
- [Suffix](naive-ui-suffix.md)
- [Tab](naive-ui-tab.md)
- [TabsButton](naive-ui-tabsbutton.md)
- [TimePicker](naive-ui-timepicker.md)
- [ToggleButton](naive-ui-togglebutton.md)
- [Transfer](naive-ui-src-legacy-transfer-src-transfer-transfer.md)
- [TransferFilter · naive-ui](naive-ui-src-legacy-transfer-src-transferfilter-transferfilter.md)
- [TransferFilter · naive-ui](naive-ui-src-transfer-src-transferfilter-transferfilter.md)
- [TreeNodeSwitcher](naive-ui-treenodeswitcher.md)
- [UploadFile](naive-ui-uploadfile.md)
- [UploadTrigger](naive-ui-uploadtrigger.md)

</details>

## Similarity

```mermaid
quadrantChart
    title Icon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Icon: [0.93, 0.50] radius: 8, color: #1a7f37
    Empty: [0.67, 0.51]
    Result: [0.67, 0.52]
    Close: [0.66, 0.62]
    Circle: [0.59, 0.57]
    Notification: [0.58, 0.42]
    NotificationEnvironment: [0.57, 0.39]
    Line: [0.57, 0.55]
    SortButton: [0.57, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Empty](naive-ui-src-empty-src-empty-empty.md) | naive-ui | Vue | 66.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only Empty can appear only sometimes, and has room for content. Not found in either: what it is for. |
| [Result](naive-ui-result.md) | naive-ui | Vue | 67.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only Result can appear only sometimes, and has room for content. Not found in either: what it is for. |
| [Close](naive-ui-close.md) | naive-ui | Vue | 73.5 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content in text. Not found in either: what it is for. |
| [Circle](naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content in text. Only Circle can appear only sometimes, has an icon that can draw a picture, and has room for content. Not found in either: what it is for. |
| [Notification](naive-ui-notification.md) | naive-ui | Vue | 61.7 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only Notification can react to hover and appear only sometimes. Not found in either: what it is for. |
| [NotificationEnvironment](naive-ui-notificationenvironment.md) | naive-ui | Vue | 59.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only NotificationEnvironment can react to hover and appear only sometimes. Not found in either: what it is for. |
| [Line](naive-ui-line.md) | naive-ui | Vue | 69.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content in text and text. Only Line can appear only sometimes, and has room for content. Not found in either: what it is for. |
| [SortButton](naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content in text. Only SortButton can appear only sometimes, and has an icon in text. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
