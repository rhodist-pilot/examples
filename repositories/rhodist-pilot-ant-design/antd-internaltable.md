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
rhodist version: source-28849daf2d67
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

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 21 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_renderTimes, classNames, styles, dropdownPrefixCls, dataSource, column, columns, pagination, loading, size, bordered, locale, rootClassName, onChange, rowSelection, getPopupContainer, scroll, sortDirections, showSorterTooltip, virtual, prefixCls, className, style, rowKey, rowClassName, children, childrenColumnName, expandIcon, expandable, expandedRowRender, expandIconColumnIndex, indentSize, title, showHeader. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 643573 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 84000 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 1.0 MB of code from outside its repository, most of it from @rc-component/table, @rc-component/select, @rc-component/tree. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 61. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 672 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 6 errors. This does not affect the score. _Effort: medium._
  - `InternalTable.tsx:355`: React Hook useMemo has missing dependencies: 'expandedRowRender', and 'expandable.expandedRowRender'
  - `InternalTable.tsx:426`: Optional chain expressions can return undefined by design: using a non-null assertion is unsafe and wrong.
  - `InternalTable.tsx:556`: React Hook useMemo has missing dependencies: 'mergedPagination', 'pagination', and 'warning'. Mutable values like 'mergedPagination.current' aren't valid dependencies because mutating them doesn't re-render the component.
  - `InternalTable.tsx:574`: React Hook useMemo has a complex expression in the dependency array.
  - `InternalTable.tsx:574`: Expected the dependency list to be an array of simple expressions (e.g. `x`, `x.y.z`, `x?.y?.z`)
  - `InternalTable.tsx:661`: React Hook useCallback has a missing dependency: 'transformTitleColumns'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 34 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: overflow, boundary. _Effort: medium._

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
    List: [0.52, 0.66]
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
| [List](antd-list.md) | antd | React | 80.3 | Both can show that it is busy, and have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only List has an image that can show an image or media and carry a label. Not found in either: what it is for. |
| [Progress](antd-components-spin-indicator-progress-progress.md) | antd | React | 67.3 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value, and have a progress bar in text. | Only this one can show that it is busy and announce changes. Not found in this one: what it is for. |
| [ProgressIcon](antd-progressicon.md) | antd | React | 79.2 | Both have a progress bar that can draw a picture, keep a value within limits and hold a value. | Only this one can show that it is busy and announce changes, and has a progress bar in text. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
