---
name: ListBody
repository: rhodist-pilot/ant-design
source: components/transfer/ListBody.tsx
framework: React
written or installed: written
owner: none
score: 75.55
findings:
  - boolean input hygiene
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ListBody

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ListBody
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ListBody"]{1.0000, 1.0000, 0.5714, 0.2214, 0.9077, 0.5000, 1.0000, 1.0000, 0.0000, 0.0455, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 20 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: filteredItems, filteredRenderItems, selectedKeys, prefixCls, style, classNames, styles, titleText, dataSource, filterOption, checkedKeys, handleFilter, onItemSelect, onItemSelectAll, onItemRemove, handleClear, showSearch, searchPlaceholder, itemUnit, itemsUnit, renderList, footer, onScroll, disabled, direction, showSelectAll, selectAllLabel, showRemove, pagination, selectionsIcon, titles, notFoundContent, remove, selectAll, deselectAll, selectCurrent, selectInvert, removeAll, removeCurrent. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 245618 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 33565 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 676.6 KB of code from outside its repository, most of it from @rc-component/select, @rc-component/form, @rc-component/trigger. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 40 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showSelectAll / showRemove. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: titleText (slot), handleFilter (event), handleClear (event), footer (slot), selectionsIcon (slot). _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `ListBody.tsx:75`: React Hook useEffect has a missing dependency: 'current'
  - `ListBody.tsx:75`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ListItem"] --> c["ListBody"]
  p1["Pagination"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ListBody
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ListBody: [0.93, 0.50] radius: 8, color: #1a7f37
    ListItem: [0.53, 0.60]
    NzPaginationSimple: [0.33, 0.43]
    CalendarFooter: [0.32, 0.61]
    DateRangePopup: [0.31, 0.48]
    NzTabNavOperation: [0.29, 0.49]
    DropdownField: [0.29, 0.12]
    NzPaginationItem: [0.29, 0.54]
    DropdownMultipleField: [0.28, 0.11]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ListItem](antd-components-transfer-listitem-listitem.md) | antd | React | 81.8 | Both have a list item that can carry a label, have text that can react to hover and be pressed, and have a button that can carry a label. | This one is a list and ListItem is a list item. Only this one has a list that can scroll, and has a list item in a list. |
| [NzPaginationSimple](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpaginationsimple.md) | ng-zorro-antd | Angular | 71.6 | Both are lists. Both can be disabled and be pressed, have a list item that can carry a label, and have text in a list item. | Only this one has a list that can scroll, has text that can react to hover, and has a button that can carry a label. Only NzPaginationSimple has a list item that can be disabled and be pressed, and has a text field that can respond to keys. |
| [CalendarFooter](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-calendarfooter.md) | ng-zorro-antd | Angular | 82.2 | Both have a button that can carry a label, be disabled and be pressed, and have a button in a list item. | Only this one has a list that can scroll, has a list item that can carry a label, and has text that can react to hover. Only CalendarFooter has a button. Not found in CalendarFooter: what it is for. |
| [DateRangePopup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both can react to hover, and have a button that can carry a label, be disabled and be pressed. | This one is a list and DateRangePopup is a list item. Only this one has a list that can scroll, and has a list item that can carry a label. Only DateRangePopup can take focus, and has a list item that can react to hover and be pressed. |
| [NzTabNavOperation](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both are lists. Both can react to hover and appear only sometimes, have a button that can be pressed, and have a list item in a list. | Only this one has a list that can scroll, has a list item that can carry a label, and has a button that can carry a label. Only NzTabNavOperation has a button that can be hidden and react to hover, and has a list item that can be pressed. |
| [DropdownField](../rhodist-pilot-spark-web/spark-dropdownfield.md) | spark | React | 52.9 | Both have a list item that can carry a label, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a list that can scroll, and has text that can react to hover and be pressed. Only DropdownField has a list item that can be selected, and has an icon in a button and room for content in a list item. Not found in DropdownField: what it is for. |
| [NzPaginationItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both can be pressed, have a list item that can carry a label, and have a button that can carry a label and be disabled. | This one is a list and NzPaginationItem is a list item. Only this one has a list that can scroll, and has text that can react to hover and be pressed. Only NzPaginationItem has a list item that can be pressed. |
| [DropdownMultipleField](../rhodist-pilot-spark-web/spark-dropdownmultiplefield.md) | spark | React | 52.1 | Both have a list item that can carry a label, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a list that can scroll, and has text that can react to hover and be pressed. Only DropdownMultipleField has a list item that can be selected, and has text in a list and an icon in a button. Not found in DropdownMultipleField: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
