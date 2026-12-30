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
rhodist version: source-253f0ffe9790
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

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 20 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: filteredItems, filteredRenderItems, selectedKeys, prefixCls, style, classNames, styles, titleText, dataSource, filterOption, checkedKeys, handleFilter, onItemSelect, onItemSelectAll, onItemRemove, handleClear, showSearch, searchPlaceholder, itemUnit, itemsUnit, renderList, footer, onScroll, disabled, direction, showSelectAll, selectAllLabel, showRemove, pagination, selectionsIcon, titles, notFoundContent, remove, selectAll, deselectAll, selectCurrent, selectInvert, removeAll, removeCurrent. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 245.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 33.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 676.6 KB of code from outside its repository, mostly from @rc-component/select, @rc-component/form, @rc-component/trigger. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 40 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showSelectAll / showRemove. Combine them into a single input that lists the options. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: titleText (slot), handleFilter (event), handleClear (event), footer (slot), selectionsIcon (slot). Rename them to match. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ListBody.tsx:75`: React Hook useEffect has a missing dependency: 'current'
  - `ListBody.tsx:75`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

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
