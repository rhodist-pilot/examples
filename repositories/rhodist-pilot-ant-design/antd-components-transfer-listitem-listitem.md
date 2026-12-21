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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, classNames, styles, renderedText, renderedEl, disabled, checked, onClick, onRemove, item, showRemove, removeLabel. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 93316 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 438.3 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 15580 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: renderedEl (slot). _Effort: large._
- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
