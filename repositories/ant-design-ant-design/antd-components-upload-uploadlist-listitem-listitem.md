---
component: ant-design/ant-design#components/upload/UploadList/ListItem.tsx:ListItem
name: ListItem
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 56.11
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.7496
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: 0.375
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - pluralization
  - simple-functions
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - ant-design/ant-design#components/watermark/index.tsx:Watermark
  - ant-design/ant-design#components/pagination/Pagination.tsx:Pagination
  - ant-design/ant-design#components/color-picker/components/ColorTrigger.tsx:ColorTrigger
  - ant-design/ant-design#components/masonry/Masonry.tsx:Masonry
  - ant-design/ant-design#components/transfer/Actions.tsx:Transfer.Operation
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1c9fcceb6167
---

# ListItem

[← all components](../../README.md) · 56.1 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ListItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ListItem"]{1.000, 0.667, 0.143, 0.000, 0.500, 0.750, 1.000, 0.000, 0.375, 0.750, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 75% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 25 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, classNames, styles, locale, file, items, listType, isImgUrl, showRemoveIcon, showDownloadIcon, showPreviewIcon, removeIcon, downloadIcon, previewIcon, extra, iconRender, actionIconRender, itemRender, onPreview, hasPreview, onClose, onDownload, progress. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 53 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 12 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/upload/UploadList/ListItem.tsx:100` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'setShowProgress' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div  text from computed
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ListItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ListItem: [0.93, 0.50] radius: 8, color: #1a7f37
    Watermark: [0.82, 0.65]
    Pagination: [0.62, 0.58]
    ColorTrigger: [0.61, 0.59]
    Masonry: [0.56, 0.62]
    Transfer.Operation: [0.48, 0.67]
    Chip: [0.23, 0.90]
    RefAutoComplete: [0.09, 0.66]
    BorderBeam: [0.08, 0.64]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.40 | 1 | [Watermark](antd-watermark.md) |
| 0.40 | 1 | [Pagination](antd-pagination.md) |
| 0.41 | 1 | [ColorTrigger](antd-colortrigger.md) |
| 0.41 | 1 | [Masonry](antd-masonry.md) |
| 0.41 | 1 | [Transfer.Operation](antd-transfer-operation.md) |
| 0.42 | 1 | [Chip](../leboncoin-spark-android/spark-chip.md) |
| 0.43 | 1 | [RefAutoComplete](antd-refautocomplete.md) |
| 0.43 | 1 | [BorderBeam](antd-borderbeam.md) |
| 0.43 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.43 | 1 | [MasonryItem](antd-masonryitem.md) |
| 0.44 | 1 | [ChipSelectable](../leboncoin-spark-android/spark-chipselectable.md) |
| 0.44 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.44 | 1 | [UploadList](antd-uploadlist.md) |
| 0.44 | 1 | [Anchor](antd-anchor.md) |
| 0.44 | 1 | [ConfiguredHighlightedCard](../leboncoin-spark-android/spark-catalog-configuredhighlightedcard.md) |
| 0.44 | 1 | [Autofill](../leboncoin-spark-android/spark-core-autofill.md) |
| 0.44 | 1 | [Circle](antd-circle.md) |
| 0.44 | 1 | [Line](antd-line.md) |
| 0.44 | 1 | [FocusScope](../radix-ui-primitives/radix-ui-react-focus-scope-focusscope.md) |
| 0.45 | 1 | [CatalogTabs](../leboncoin-spark-android/spark-catalog-catalogtabs.md) |
| 0.45 | 1 | [ConfiguratorComponentsScreen](../leboncoin-spark-android/spark-catalog-configuratorcomponentsscreen.md) |
| 0.45 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.45 | 1 | [Collapse](antd-collapse.md) |
| 0.45 | 1 | [Cell](../leboncoin-spark-android/spark-cell.md) |
| 0.45 | 1 | [OutlinedBorderContainerBox](../leboncoin-spark-android/spark-outlinedbordercontainerbox.md) |
| 0.45 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.45 | 1 | [Space.Compact](antd-space-compact.md) |
| 0.46 | 1 | [Skeleton](antd-skeleton.md) |
| 0.46 | 1 | [ScrollBar](../react-component-virtual-list/rc-component-virtual-list-scrollbar.md) |
| 0.46 | 1 | [Progress](antd-components-image-progress-progress.md) |
| 0.46 | 1 | [Card.Grid](antd-card-grid.md) |
| 0.46 | 1 | [FileUploadSingleButton](../leboncoin-spark-android/spark-fileuploadsinglebutton.md) |
| 0.46 | 1 | [Popover](antd-popover.md) |
| 0.46 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.46 | 1 | [Carousel](antd-carousel.md) |
| 0.46 | 1 | [ComponentsScreen](../leboncoin-spark-android/spark-catalog-componentsscreen.md) |
| 0.46 | 1 | [Meta](antd-meta.md) |
| 0.46 | 2 | [ProgressTrackerColumn](../leboncoin-spark-android/spark-progresstrackercolumn.md), [ProgressTrackerRow](../leboncoin-spark-android/spark-progresstrackerrow.md) |
| 0.46 | 1 | [ColorPresets](antd-colorpresets.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/upload/UploadList/ListItem.tsx`
- Read on 2026-12-02
- Fingerprint `1c9fcceb6167`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
