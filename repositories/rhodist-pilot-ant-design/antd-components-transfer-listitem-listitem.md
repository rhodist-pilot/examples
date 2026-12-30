---
name: ListItem
repository: rhodist-pilot/ant-design
source: components/transfer/ListItem.tsx
framework: React
written or installed: written
owner: none
score: 81.79
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ListItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ListItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ListItem"]{1.0000, 1.0000, 0.5583, 0.2143, 0.9077, 0.5000, 0.9167, 1.0000, 1.0000, 0.6667, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, classNames, styles, renderedText, renderedEl, disabled, checked, onClick, onRemove, item, showRemove, removeLabel. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 93.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 438.3 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 15.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: renderedEl (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Checkbox"] --> c["ListItem"]
  p1["DeleteOutlined"] --> c
  c --> u0["ListBody"]
```

**Components built on ListItem**

- [ListBody](antd-listbody.md)

## Similarity

```mermaid
quadrantChart
    title ListItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ListItem: [0.93, 0.50] radius: 8, color: #1a7f37
    NzPaginationItem: [0.54, 0.43]
    ListBody: [0.53, 0.40]
    DateRangePopup: [0.51, 0.38]
    ProgressTracker.Step: [0.43, 0.53]
    FileUpload.RejectedFile: [0.37, 0.47]
    WaStep: [0.36, 0.46]
    CalendarFooter: [0.34, 0.51]
    Pagination.Item: [0.33, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzPaginationItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both are list items. Both can be pressed, have a list item that can carry a label, and have a button that can carry a label and be disabled. | Only this one has text that can react to hover and be pressed, and has a button that can be pressed. Only NzPaginationItem has a list item that can be pressed. |
| [ListBody](antd-listbody.md) | antd | React | 75.5 | Both have a list item that can carry a label, have text that can react to hover and be pressed, and have a button that can carry a label. | This one is a list item and ListBody is a list. Only ListBody has a list that can scroll, and has a list item in a list. |
| [DateRangePopup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both are list items. Both can react to hover, and have a button that can carry a label, be disabled and be pressed. | Only this one has a list item that can carry a label. Only DateRangePopup can take focus, and has a list item that can react to hover and be pressed. |
| [ProgressTracker.Step](../rhodist-pilot-spark-web/spark-ui-components-progresstracker-step.md) | @spark-ui/components | React | 83.7 | Both are list items. Both have a button that can carry a label, be disabled and be pressed, and have a button in a list item. | Only this one has a list item that can carry a label, and has text that can react to hover and be pressed. Only ProgressTracker.Step has a list item that can mark the current item, and has room for content in a button. |
| [FileUpload.RejectedFile](../rhodist-pilot-spark-web/spark-ui-components-fileupload-rejectedfile.md) | @spark-ui/components | React | 80.0 | Both are list items. Both have a button that can be disabled and be pressed, have text that can show content, and have a button in a list item. | Only this one has a list item that can carry a label, has text that can react to hover, and has a button that can carry a label. Only FileUpload.RejectedFile can be hidden, and has a button that can announce changes and show that it is busy. |
| [WaStep](../rhodist-pilot-webawesome/awesome-me-webawesome-wastep.md) | @awesome.me/webawesome | Lit | 79.6 | Both are list items. Both have a button that can be disabled, have text that can show content, and have a button in a list item and a list item. | Only this one has a list item that can carry a label, has text that can react to hover, and has a button that can carry a label. Only WaStep has a list item that can show that it is busy and mark the current item, and has a button that can mark the current item. |
| [CalendarFooter](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-calendarfooter.md) | ng-zorro-antd | Angular | 82.2 | Both have a button that can carry a label, be disabled and be pressed, and have a button in a list item. | Only this one has a list item that can carry a label, and has text that can react to hover. Only CalendarFooter has a list item in a list, a list and a button. Not found in CalendarFooter: what it is for. |
| [Pagination.Item](../rhodist-pilot-spark-web/spark-ui-components-pagination-item.md) | @spark-ui/components | React | 84.2 | Both are list items. Both have a button that can be disabled and be pressed, have text that can show content, and have a button in a list item. | Only this one has a list item that can carry a label, has text that can react to hover, and has a button that can carry a label. Only Pagination.Item has a button that can announce changes and show that it is busy, and has a link that can go somewhere. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
