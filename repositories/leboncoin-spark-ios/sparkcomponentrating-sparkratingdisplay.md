---
component: leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Display/View/SwiftUI/SparkRatingDisplay.swift:SparkRatingDisplay
name: SparkRatingDisplay
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 71.11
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
  token-compliance: 0.4
  versioning: 1
findings: 10
failing:
  - element-access
  - empty-state-handling
  - error-containment
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - pluralization
  - spacing-tokens
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Card/Sources/Core/Template/AwarenessCard/View/SparkAwarenessCard.swift:SparkAwarenessCard
  - leboncoin/spark-ios#Modules/Components/CircularMeter/Sources/Core/View/SparkCircularMeter.swift:SparkCircularMeter
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/SwiftUI/SparkTag.swift:SparkTag
  - leboncoin/spark-ios#Modules/Common/Sources/Core/View/Stack/SwiftUI/ReversibleHStack.swift:ReversibleHStack
  - huntabyte/bits-ui#docs/src/lib/components/component-preview.svelte:ComponentPreview
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 57c998c46b1c
---

# SparkRatingDisplay

[← all components](../../README.md) · 71.1 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkRatingDisplay
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkRatingDisplay"]{1.000, 0.400, 0.539, 0.578, 0.920, 1.000, 0.983, 1.000, 0.000, 0.100, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 · 1 could not be checked | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 2 | 40%, below threshold |
| API Design | 0.10 | 70% | 2 of 5 | 54%, below threshold |
| Documentation | 0.10 | 70% | 4 of 6 | 58%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 98% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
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
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing optional inputs | Resilience & Error Handling | 20% | Every optional input can be left out without breaking the component. | Add defensive access for the 8 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input documentation | Documentation | 27% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: additionalLabel, additionalText, countLabel, countText, label, text, valueLabel, valueText. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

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
| [RatingStarView](sparkcomponentrating-ratingstarview.md) | — | 84.0 |
| [SparkHStack](sparkcommon-sparkhstack.md) | — | 69.5 |

## How it compares

```mermaid
quadrantChart
    title SparkRatingDisplay
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkRatingDisplay: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkAwarenessCard: [0.82, 0.35]
    SparkCircularMeter: [0.69, 0.71]
    SparkTag: [0.29, 0.25]
    ReversibleHStack: [0.23, 0.44]
    ComponentPreview: [0.22, 0.10]
    SparkDivider: [0.21, 0.83]
    DemoCodeContainer: [0.17, 0.16]
    DemoContainer: [0.08, 0.27]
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
| 0.43 | 1 | [Skeleton.Line](../leboncoin-spark-web/spark-ui-components-skeleton-line.md) |
| 0.43 | 1 | [FormItemInput](../ant-design-ant-design/antd-formiteminput.md) |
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
| 0.44 | 1 | [WaQrCode](../shoelace-style-webawesome/awesome-me-webawesome-waqrcode.md) |
| 0.44 | 1 | [SparkButton](sparkcomponentbutton-sparkbutton.md) |
| 0.44 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.44 | 1 | [SparkDotsIndicator](sparkcomponentdotsindicator-sparkdotsindicator.md) |
| 0.45 | 1 | [SnackbarView](sparkcomponentsnackbar-snackbarview.md) |
| 0.45 | 1 | [ScrollingList.Items](../leboncoin-spark-web/spark-ui-components-scrollinglist-items.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Rating/Sources/Core/Display/View/SwiftUI/SparkRatingDisplay.swift`
- Read on 2026-12-02
- Fingerprint `57c998c46b1c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
