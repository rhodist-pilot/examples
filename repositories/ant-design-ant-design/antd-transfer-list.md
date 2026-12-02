---
component: ant-design/ant-design#components/transfer/Section.tsx:Transfer.List
name: Transfer.List
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 69.89
dimensions:
  accessibility: null
  api-design: 0.5111
  code-quality: 0.6378
  composition: 1
  dependencies: 1
  documentation: 0.1531
  i18n: 0.4
  performance: 0.5
  resilience: 0.3334
  security: 1
  testing: 0.9077
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - boolean-input-hygiene
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - lint-compliance
  - pluralization
  - simple-functions
  - usage-examples
  - usage-guidance
similar:
  - ankeetmaini/react-infinite-scroll-component#src/index.tsx:InfiniteScroll
  - ant-design/ant-design#components/transfer/index.tsx:Transfer
  - ant-design/ant-design#components/table/hooks/useFilter/FilterDropdown.tsx:FilterDropdown
  - ant-design/ant-design#components/drawer/DrawerPanel.tsx:DrawerPanel
  - ant-design/ant-design#components/list/Item.tsx:Meta
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 13d188688cc6
---

# Transfer.List

[← all components](../../README.md) · 69.9 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Transfer.List
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Transfer.List"]{1.000, 0.511, 0.153, 0.908, 0.500, 0.638, 1.000, 0.400, 0.333, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 6 | 51%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 15%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 91% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 8 | 64%, below threshold |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 40%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 33%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 28 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 37 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input documentation | Documentation | 4% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, style, classNames, styles, titleText, dataSource, filterOption, checkedKeys, handleFilter, onItemSelect, onItemSelectAll, onItemRemove, handleClear, showSearch, searchPlaceholder, itemUnit, itemsUnit, renderList, footer, onScroll, disabled, direction, showSelectAll, selectAllLabel, showRemove, pagination, selectionsIcon. |
| Input defaults | API Design | 36% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Lint violations | Code Quality | 40% | The component's code meets the organization's lint rules. | Fix the 4 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Boolean inputs | API Design | 50% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: showSelectAll / showRemove. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## What the linter found

4 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/transfer/Section.tsx:232` | `react/exhaustive-deps` | error | React Hook useMemo has missing dependencies: 'renderItem', and 'matchFilter' |
| `components/transfer/Section.tsx:240` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: direction |
| `components/transfer/Section.tsx:240` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: filterOption |
| `components/transfer/Section.tsx:240` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: render |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div             text from computed
└─ div          text from computed
   ├─ Fragment  when showSelectAll is true
   ├─ span      text from i18n
   └─ span      text from prop
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Transfer.List
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Transfer.List: [0.93, 0.50] radius: 8, color: #1a7f37
    InfiniteScroll: [0.82, 0.22]
    Transfer: [0.50, 0.51]
    FilterDropdown: [0.21, 0.10]
    DrawerPanel: [0.19, 0.45]
    Meta: [0.15, 0.51]
    ItemHolder: [0.15, 0.13]
    ListItem · antd: [0.14, 0.22]
    Watermark: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.43 | 1 | [InfiniteScroll](../ankeetmaini-react-infinite-scroll-component/react-infinite-scroll-component-infinitescroll.md) |
| 0.45 | 1 | [Transfer](antd-transfer.md) |
| 0.47 | 1 | [FilterDropdown](antd-filterdropdown.md) |
| 0.47 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.47 | 1 | [Meta](antd-meta.md) |
| 0.48 | 1 | [ItemHolder](antd-itemholder.md) |
| 0.48 | 1 | [ListItem · antd](antd-components-upload-uploadlist-listitem-listitem.md) |
| 0.48 | 1 | [Watermark](antd-watermark.md) |
| 0.48 | 1 | [BorderBeam](antd-borderbeam.md) |
| 0.49 | 1 | [ListItem · antd](antd-components-transfer-listitem-listitem.md) |
| 0.49 | 1 | [Statistic](antd-statistic.md) |
| 0.49 | 1 | [EllipsisMeasure](antd-ellipsismeasure.md) |
| 0.49 | 1 | [Anchor](antd-anchor.md) |
| 0.49 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.49 | 1 | [Circle](antd-circle.md) |
| 0.49 | 1 | [Spin](antd-spin.md) |
| 0.50 | 1 | [Item](antd-item.md) |
| 0.50 | 1 | [Card](antd-card.md) |
| 0.50 | 1 | [StatusProvider](antd-statusprovider.md) |
| 0.50 | 1 | [Transfer.Operation](antd-transfer-operation.md) |
| 0.50 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.50 | 1 | [Carousel](antd-carousel.md) |
| 0.50 | 1 | [Autofill](../leboncoin-spark-android/spark-core-autofill.md) |
| 0.51 | 1 | [Cascader](antd-cascader.md) |
| 0.51 | 1 | [FileUploadSingleButton](../leboncoin-spark-android/spark-fileuploadsinglebutton.md) |
| 0.51 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.51 | 1 | [CollapsePanel · antd](antd-collapsepanel.md) |
| 0.51 | 1 | [CollapsePanel · @rc-component/collapse](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.51 | 1 | [FileUploadButton](../leboncoin-spark-android/spark-fileuploadbutton.md) |
| 0.51 | 1 | [Collapse](antd-collapse.md) |
| 0.51 | 1 | [Masonry](antd-masonry.md) |
| 0.52 | 1 | [TopAppBarLayout](../leboncoin-spark-android/spark-topappbarlayout.md) |
| 0.52 | 1 | [SparkToggleLabelledContainer](../leboncoin-spark-android/spark-sparktogglelabelledcontainer.md) |
| 0.52 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.52 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.52 | 1 | [Popconfirm](antd-popconfirm.md) |
| 0.52 | 1 | [Badge](antd-badge.md) |
| 0.52 | 1 | [Result](antd-result.md) |
| 0.52 | 1 | [List](antd-list.md) |
| 0.52 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |

## Where these numbers came from

- Source: `components/transfer/Section.tsx`
- Read on 2026-12-02
- Fingerprint `13d188688cc6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
