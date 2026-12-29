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
rhodist version: source-104857db1256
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

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 14 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, style, classNames, styles, titleText, dataSource, filterOption, checkedKeys, handleFilter, onItemSelect, onItemSelectAll, onItemRemove, handleClear, showSearch, searchPlaceholder, itemUnit, itemsUnit, renderList, footer, onScroll, disabled, direction, showSelectAll, selectAllLabel, showRemove, pagination, selectionsIcon, titles, notFoundContent, remove, selectAll, deselectAll, selectCurrent, selectInvert, removeAll, removeCurrent. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 37 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showSelectAll / showRemove. Combine them into a single input that lists the options. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: titleText (slot), handleFilter (event), handleClear (event), footer (slot), selectionsIcon (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 450.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 59.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 802.6 KB of code from outside its repository, mostly from @rc-component/select, @rc-component/form, @rc-component/trigger. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 37 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 408 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 4 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Section.tsx:232`: React Hook useMemo has missing dependencies: 'renderItem', and 'matchFilter'
  - `Section.tsx:240`: React Hook useMemo has unnecessary dependency: direction
  - `Section.tsx:240`: React Hook useMemo has unnecessary dependency: filterOption
  - `Section.tsx:240`: React Hook useMemo has unnecessary dependency: render
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
