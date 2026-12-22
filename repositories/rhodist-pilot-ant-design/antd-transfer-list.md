---
name: Transfer.List
repository: rhodist-pilot/ant-design
source: components/transfer/Section.tsx
framework: React
written or installed: written
owner: none
score: 74.89
findings:
  - boolean input hygiene
  - component description
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Transfer.List

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Transfer.List
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Transfer.List"]{1.0000, 1.0000, 0.4586, 0.2220, 0.9077, 0.5000, 0.6367, 1.0000, 0.6400, 0.2084, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 14 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, style, classNames, styles, titleText, dataSource, filterOption, checkedKeys, handleFilter, onItemSelect, onItemSelectAll, onItemRemove, handleClear, showSearch, searchPlaceholder, itemUnit, itemsUnit, renderList, footer, onScroll, disabled, direction, showSelectAll, selectAllLabel, showRemove, pagination, selectionsIcon, titles, notFoundContent, remove, selectAll, deselectAll, selectCurrent, selectInvert, removeAll, removeCurrent. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 37 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showSelectAll / showRemove. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: titleText (slot), handleFilter (event), handleClear (event), footer (slot), selectionsIcon (slot). _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 450453 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 59302 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 802.6 KB of code from outside its repository, most of it from @rc-component/select, @rc-component/form, @rc-component/trigger. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 37. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 408 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 4 errors. This does not affect the score. _Effort: medium._
  - `Section.tsx:232`: React Hook useMemo has missing dependencies: 'renderItem', and 'matchFilter'
  - `Section.tsx:240`: React Hook useMemo has unnecessary dependency: direction
  - `Section.tsx:240`: React Hook useMemo has unnecessary dependency: filterOption
  - `Section.tsx:240`: React Hook useMemo has unnecessary dependency: render
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Checkbox"] --> c["Transfer.List"]
  p1["DownOutlined"] --> c
  p2["Dropdown"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Transfer.List
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Transfer.List: [0.93, 0.50] radius: 8, color: #1a7f37
    Group: [0.61, 0.51]
    Checkbox: [0.59, 0.59]
    Cell: [0.59, 0.32]
    Ellipsis: [0.59, 0.23]
    NPerformantEllipsis: [0.59, 0.42]
    ContextMenuTrigger: [0.57, 0.52]
    Radio: [0.49, 0.60]
    RadioButton: [0.49, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Group](antd-components-checkbox-group-group.md) | antd | React | 75.3 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Not found in either: what it is for. |
| [Checkbox](antd-checkbox.md) | antd | React | 80.0 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one has room for content. Not found in either: what it is for. |
| [Cell](../rhodist-pilot-naive-ui/naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only Cell can appear elsewhere on the page. Not found in this one: what it is for. |
| [Ellipsis](../rhodist-pilot-naive-ui/naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only Ellipsis can appear elsewhere on the page. Not found in this one: what it is for. |
| [NPerformantEllipsis](../rhodist-pilot-naive-ui/naive-ui-nperformantellipsis.md) | naive-ui | Vue | 70.0 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only NPerformantEllipsis can appear elsewhere on the page. Not found in this one: what it is for. |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 76.0 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one has room for content in text and room for content. Not found in either: what it is for. |
| [Radio](antd-radio.md) | antd | React | 80.8 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one has room for content. Only Radio has text that can carry a label. Not found in either: what it is for. |
| [RadioButton](antd-radiobutton.md) | antd | React | 76.6 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one has room for content. Only RadioButton has text that can carry a label. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
