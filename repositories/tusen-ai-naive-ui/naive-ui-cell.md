---
component: tusen-ai/naive-ui#src/data-table/src/TableParts/Cell.tsx:Cell
name: Cell
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 59.14
dimensions:
  accessibility: null
  api-design: 0.4714
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.206
  resilience: 0.3333
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - required-input-defaults
  - small-bundle
  - small-compressed-bundle
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/data-table/src/HeaderButton/SortButton.tsx:SortButton
  - tusen-ai/naive-ui#src/transfer/src/TransferList.tsx:TransferList
  - tusen-ai/naive-ui#src/countdown/src/Countdown.tsx:Countdown
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-node-checkbox.component.ts:NzTreeNodeBuiltinCheckbox
  - tailwindlabs/headlessui#playgrounds/vue/src/App.vue:App
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ed0cda3ca075
---

# Cell

[← all components](../../README.md) · 59.1 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Cell
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Cell"]{1.000, 0.471, 0.143, 0.000, 0.206, 1.000, 1.000, 0.333, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 47%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 21%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 33%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, row, index, column, isSummary, mergedTheme, renderCell. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'row', 'column', 'mergedTheme', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 102028 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Compressed bundle size | Performance | 7% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 14679 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Typed inputs | API Design | 43% | Every input declares its type. | Add types to every public input. Untyped: row, column, mergedTheme, renderCell. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 1 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
NPerformantEllipsis  conditionally rendered
NEllipsis            conditionally rendered
span                 conditionally rendered
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NEllipsis | `../../../ellipsis/src/Ellipsis` | _not audited_ |
| [NPerformantEllipsis](naive-ui-nperformantellipsis.md) | `../../../ellipsis/src/PerformantEllipsis` | 64.4 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Cell
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Cell: [0.93, 0.50] radius: 8, color: #1a7f37
    SortButton: [0.82, 0.46]
    TransferList · naive-ui: [0.61, 0.72]
    Countdown: [0.22, 0.66]
    NzTreeNodeBuiltinCheckbox: [0.19, 0.90]
    App: [0.17, 0.39]
    UploadProgress: [0.15, 0.72]
    DropdownOption: [0.13, 0.50]
    TransferList · naive-ui: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [SortButton](naive-ui-sortbutton.md) |
| 0.17 | 1 | [TransferList · naive-ui](naive-ui-src-transfer-src-transferlist-transferlist.md) |
| 0.21 | 1 | [Countdown](naive-ui-countdown.md) |
| 0.21 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.22 | 1 | [App](../tailwindlabs-headlessui/playground-vue-app.md) |
| 0.22 | 1 | [UploadProgress](naive-ui-uploadprogress.md) |
| 0.22 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.23 | 1 | [TransferList · naive-ui](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.23 | 1 | [DropdownGroup](naive-ui-dropdowngroup.md) |
| 0.23 | 1 | [NzStatisticContentValue](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.23 | 1 | [RatingStarView](../leboncoin-spark-ios/sparkcomponentrating-ratingstarview.md) |
| 0.23 | 1 | [CheckboxLabel](../leboncoin-spark-web/spark-ui-components-checkboxlabel.md) |
| 0.24 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.24 | 1 | [NzTreeDropIndicator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreedropindicator.md) |
| 0.24 | 1 | [FilterButton](naive-ui-filterbutton.md) |
| 0.24 | 1 | [MotionWrapper](naive-ui-motionwrapper.md) |
| 0.24 | 1 | [SlotMachine](naive-ui-slotmachine.md) |
| 0.24 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.24 | 1 | [SelectionMenu](naive-ui-selectionmenu.md) |
| 0.24 | 1 | [Menu.Separator](../leboncoin-spark-web/spark-ui-components-menu-separator.md) |
| 0.24 | 2 | [Carousel.NextButton](../leboncoin-spark-web/spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](../leboncoin-spark-web/spark-ui-components-carousel-prevbutton.md) |
| 0.24 | 1 | [PopperContent](../huntabyte-bits-ui/bits-ui-poppercontent.md) |
| 0.24 | 5 | [AlertDialog.Portal](../leboncoin-spark-web/spark-ui-components-alertdialog-portal.md), [Dialog.Portal](../leboncoin-spark-web/spark-ui-components-dialog-portal.md), [Drawer.Portal](../leboncoin-spark-web/spark-ui-components-drawer-portal.md), [InputGroup.LeadingIcon](../leboncoin-spark-web/spark-ui-components-inputgroup-leadingicon.md), [InputGroup.TrailingIcon](../leboncoin-spark-web/spark-ui-components-inputgroup-trailingicon.md) |
| 0.24 | 1 | [CollapseItemContent](naive-ui-collapseitemcontent.md) |
| 0.25 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.25 | 1 | [Progress.Track](../leboncoin-spark-web/spark-ui-components-progress-track.md) |
| 0.25 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.25 | 1 | [AnchorAdapter](naive-ui-anchoradapter.md) |
| 0.25 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.25 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.25 | 1 | [Table.Cell](../leboncoin-spark-web/spark-ui-components-table-cell.md) |
| 0.25 | 1 | [TsConfigProvider](naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.25 | 2 | [NzSliderMarks](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidermarks.md), [NzSliderStep](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsliderstep.md) |
| 0.25 | 1 | [BaseAnchor](naive-ui-baseanchor.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/data-table/src/TableParts/Cell.tsx`
- Read on 2026-12-02
- Fingerprint `ed0cda3ca075`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
