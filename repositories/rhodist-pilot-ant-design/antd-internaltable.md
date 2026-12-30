---
name: InternalTable
repository: rhodist-pilot/ant-design
source: components/table/InternalTable.tsx
framework: React
written or installed: written
owner: none
score: 70.74
findings:
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# InternalTable

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title InternalTable
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["InternalTable"]{1.0000, 0.7143, 0.2143, 0.9385, 0.5000, 0.6467, 1.0000, 0.0000, 0.1818, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 21 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_renderTimes, classNames, styles, dropdownPrefixCls, dataSource, column, columns, pagination, loading, size, bordered, locale, rootClassName, onChange, rowSelection, getPopupContainer, scroll, sortDirections, showSorterTooltip, virtual, prefixCls, className, style, rowKey, rowClassName, children, childrenColumnName, expandIcon, expandable, expandedRowRender, expandIconColumnIndex, indentSize, title, showHeader. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 643.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 84.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 1.0 MB of code from outside its repository, mostly from @rc-component/table, @rc-component/select, @rc-component/tree. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 61 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 672 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 6 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `InternalTable.tsx:355`: React Hook useMemo has missing dependencies: 'expandedRowRender', and 'expandable.expandedRowRender'
  - `InternalTable.tsx:426`: Optional chain expressions can return undefined by design: using a non-null assertion is unsafe and wrong.
  - `InternalTable.tsx:556`: React Hook useMemo has missing dependencies: 'mergedPagination', 'pagination', and 'warning'. Mutable values like 'mergedPagination.current' aren't valid dependencies because mutating them doesn't re-render the component.
  - `InternalTable.tsx:574`: React Hook useMemo has a complex expression in the dependency array.
  - `InternalTable.tsx:574`: Expected the dependency list to be an array of simple expressions (e.g. `x`, `x.y.z`, `x?.y?.z`)
  - `InternalTable.tsx:661`: React Hook useCallback has a missing dependency: 'transformTitleColumns'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 34 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["HeaderTableContext.Provider"] --> c["InternalTable"]
  p1["Pagination"] --> c
  p2["Spin"] --> c
  p3["TableComponent"] --> c
  c --> u0["Table"]
```

**Components built on InternalTable**

- [Table](antd-table.md)

## Similarity

```mermaid
quadrantChart
    title InternalTable
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    InternalTable: [0.93, 0.50] radius: 8, color: #1a7f37
    Mentions: [0.63, 0.59]
    Spin: [0.63, 0.75]
    Table: [0.63, 0.52]
    Indicator: [0.53, 0.34]
    Looper: [0.53, 0.32]
    List: [0.52, 0.67]
    Progress: [0.51, 0.44]
    ProgressIcon: [0.42, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Mentions](antd-mentions.md) | antd | React | 76.4 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Not found in either: what it is for. |
| [Spin](antd-spin.md) | antd | React | 85.6 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Not found in either: what it is for. |
| [Table](antd-table.md) | antd | React | 71.7 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Not found in either: what it is for. |
| [Indicator](antd-indicator.md) | antd | React | 61.0 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only this one can show that it is busy, announce changes and show content. Not found in either: what it is for. |
| [Looper](antd-looper.md) | antd | React | 60.2 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only this one can show that it is busy, announce changes and show content. Not found in either: what it is for. |
| [List](antd-list.md) | antd | React | 81.1 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only List has an image that can show an image or media and carry a label. Not found in either: what it is for. |
| [Progress](antd-components-spin-indicator-progress-progress.md) | antd | React | 67.3 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only this one can show that it is busy and announce changes. Not found in this one: what it is for. |
| [ProgressIcon](antd-progressicon.md) | antd | React | 79.2 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only this one can show that it is busy and announce changes, and has a progress bar in text. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
