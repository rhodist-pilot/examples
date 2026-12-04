---
component: leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Display/View/SwiftUI/SparkRatingDisplay.swift:SparkRatingDisplay
name: SparkRatingDisplay
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 81
dimensions:
  accessibility: 1
  api-design: 0.5389
  code-quality: 0.9833
  composition: 1
  dependencies: 1
  documentation: 0.5779
  i18n: 0
  performance: 1
  resilience: 0.1
  security: 1
  testing: 0.92
  token-compliance: 1
  versioning: 1
findings: 9
failing:
  - element-access
  - empty-state-handling
  - error-containment
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - pluralization
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Card/Sources/Core/Template/AwarenessCard/View/SparkAwarenessCard.swift:SparkAwarenessCard
  - leboncoin/spark-ios#Modules/Components/CircularMeter/Sources/Core/View/SparkCircularMeter.swift:SparkCircularMeter
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/SwiftUI/SparkTag.swift:SparkTag
  - leboncoin/spark-ios#Modules/Common/Sources/Core/View/Stack/SwiftUI/ReversibleHStack.swift:ReversibleHStack
  - huntabyte/bits-ui#docs/src/lib/components/component-preview.svelte:ComponentPreview
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 42d03b59afee
---

# SparkRatingDisplay

[← all components](../../README.md) · 81.0 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkRatingDisplay
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkRatingDisplay"]{1.000, 1.000, 0.539, 0.578, 0.920, 1.000, 0.983, 1.000, 0.000, 0.100, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 2 of 2 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 54%, below threshold |
| Documentation | 0.10 | 70% | 4 of 6 | 58%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 98% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 10%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: additionalLabel (slot), countLabel (slot), label (slot), valueLabel (slot). |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing optional inputs | Resilience & Error Handling | 20% | Every optional input can be left out without breaking the component. | Add defensive access for the 8 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input documentation | Documentation | 27% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: additionalLabel, additionalText, countLabel, countText, label, text, valueLabel, valueText. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## What it renders

7 elements, nested 4 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkHStack              accessibilityElement="combine"  ·  accessibilityIdentifier="(dynamic)"  ·  accessibilityValue="(dynamic)"  ·  1 styles
├─ SparkHStack           accessibilityElement="ignore"  ·  1 styles
│  └─ ForEach
│     └─ RatingStarView  for each item
├─ self
├─ self
└─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [RatingStarView](sparkcomponentrating-ratingstarview.md) | — | 83.4 |
| [SparkHStack](sparkcommon-sparkhstack.md) | — | 81.1 |

## How it compares

```mermaid
quadrantChart
    title SparkRatingDisplay
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkRatingDisplay: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkAwarenessCard: [0.82, 0.47]
    SparkCircularMeter: [0.69, 0.51]
    SparkTag: [0.29, 0.47]
    ReversibleHStack: [0.23, 0.50]
    ComponentPreview: [0.22, 0.10]
    SparkDivider: [0.21, 0.51]
    DemoCodeContainer: [0.17, 0.15]
    DemoContainer: [0.08, 0.21]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [SparkAwarenessCard](sparkcomponentcard-sparkawarenesscard.md) |
| 0.35 | 1 | [SparkCircularMeter](sparkcomponentcircularmeter-sparkcircularmeter.md) |
| 0.39 | 1 | [SparkTag](sparkcomponenttag-sparktag.md) |
| 0.39 | 1 | [ReversibleHStack](sparkcommon-reversiblehstack.md) |
| 0.39 | 1 | [ComponentPreview](../huntabyte-bits-ui/docs-componentpreview.md) |
| 0.39 | 1 | [SparkDivider](sparkcomponentdivider-sparkdivider.md) |
| 0.40 | 1 | [DemoCodeContainer](../huntabyte-bits-ui/docs-democodecontainer.md) |
| 0.41 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.41 | 1 | [ComponentViewable](sparkdemo-componentviewable.md) |
| 0.41 | 1 | [MainView](sparkdemo-mainview.md) |
| 0.41 | 1 | [SubItem](../huntabyte-bits-ui/docs-subitem.md) |
| 0.42 | 1 | [Avatar.Group](../ant-design-ant-design/antd-avatar-group.md) |
| 0.42 | 1 | [SparkSegmentedGauge](sparkcomponentsegmentedgauge-sparksegmentedgauge.md) |
| 0.42 | 1 | [TextFieldAddon](sparkcomponenttextinput-textfieldaddon.md) |
| 0.42 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.42 | 1 | [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) |
| 0.42 | 1 | [PurePanel](../ant-design-ant-design/antd-components-notification-purepanel-purepanel.md) |
| 0.42 | 2 | [ConfigurationItemView](sparkdemo-configurationitemview.md), [ItemConfigurationView](sparkdemo-itemconfigurationview.md) |
| 0.43 | 1 | [FormItemInput](../ant-design-ant-design/antd-formiteminput.md) |
| 0.43 | 1 | [Skeleton.Line](../leboncoin-spark-web/spark-ui-components-skeleton-line.md) |
| 0.43 | 1 | [Item](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-vercel-item-item.md) |
| 0.43 | 1 | [PreviewTheme](../leboncoin-spark-android/spark-catalog-previewtheme.md) |
| 0.44 | 1 | [Indicator](../ant-design-ant-design/antd-indicator.md) |
| 0.44 | 1 | [Menu.SubMenu](../ant-design-ant-design/antd-menu-submenu.md) |
| 0.44 | 3 | [Layout.Content](../ant-design-ant-design/antd-layout-content.md), [Layout.Footer](../ant-design-ant-design/antd-layout-footer.md), [Layout.Header](../ant-design-ant-design/antd-layout-header.md) |
| 0.44 | 1 | [Table.Body](../leboncoin-spark-web/spark-ui-components-table-body.md) |
| 0.44 | 1 | [SparkFileUploadPreviewGroup](sparkcomponentfileupload-sparkfileuploadpreviewgroup.md) |
| 0.44 | 1 | [IconView](sparkcomponenticon-iconview.md) |
| 0.44 | 1 | [SparkSegmentedControl](sparkcomponentsegmentedcontrol-sparksegmentedcontrol.md) |
| 0.44 | 1 | [Menu.Item](../ant-design-ant-design/antd-menu-item.md) |
| 0.44 | 1 | [SparkTabItem](sparkcomponenttab-sparktabitem.md) |
| 0.44 | 1 | [SparkButton](sparkcomponentbutton-sparkbutton.md) |
| 0.44 | 1 | [WaQrCode](../shoelace-style-webawesome/awesome-me-webawesome-waqrcode.md) |
| 0.44 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.45 | 1 | [SparkDotsIndicator](sparkcomponentdotsindicator-sparkdotsindicator.md) |
| 0.45 | 1 | [SnackbarView](sparkcomponentsnackbar-snackbarview.md) |
| 0.45 | 1 | [ScrollingList.Items](../leboncoin-spark-web/spark-ui-components-scrollinglist-items.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Rating/Sources/Core/Display/View/SwiftUI/SparkRatingDisplay.swift`
- Read on 2026-12-04
- Fingerprint `42d03b59afee`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
