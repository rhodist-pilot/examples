---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/snackbars/Snackbar.kt:Snackbar
name: Snackbar
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 89.17
dimensions:
  accessibility: null
  api-design: 0.8445
  code-quality: 0.8333
  composition: 1
  dependencies: 1
  documentation: 0.9063
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 6
failing:
  - few-runtime-dependencies
  - input-defaults
  - input-naming
  - small-files
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/fileupload/FileUpload.kt:ButtonSingleSelect
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/fileupload/FileUploadButton.kt:FileUploadSingleButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/fileupload/FileUpload.kt:Button
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/fileupload/FileUploadButton.kt:FileUploadButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/PermanentDrawerSheet.kt:PermanentDrawerSheet
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 80e05a1c8946
---

# Snackbar

[← all components](../../README.md) · 89.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title Snackbar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Snackbar"]{1.000, 0.845, 0.906, 0.892, 0.333, 0.833, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 84% |
| Documentation | 0.10 | 70% | 6 of 7 | 91% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 83% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 914 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 40% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input naming | API Design | 67% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkSnackbar
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkSnackbar](spark-sparksnackbar.md) | — | 81.8 |

## How it compares

```mermaid
quadrantChart
    title Snackbar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Snackbar: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonSingleSelect: [0.82, 0.34]
    FileUploadSingleButton: [0.73, 0.28]
    Button: [0.47, 0.20]
    FileUploadButton: [0.38, 0.14]
    PermanentDrawerSheet: [0.18, 0.40]
    Chip: [0.17, 0.57]
    SnackBarContent: [0.12, 0.10]
    SparkSnackbar: [0.08, 0.26]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [ButtonSingleSelect](spark-buttonsingleselect.md) |
| 0.31 | 1 | [FileUploadSingleButton](spark-fileuploadsinglebutton.md) |
| 0.32 | 1 | [Button](spark-com-adevinta-spark-components-fileupload-fileupload-49784061-button.md) |
| 0.32 | 1 | [FileUploadButton](spark-fileuploadbutton.md) |
| 0.33 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.33 | 1 | [Chip](spark-chip.md) |
| 0.33 | 1 | [SnackBarContent](spark-snackbarcontent.md) |
| 0.33 | 1 | [SparkSnackbar](spark-sparksnackbar.md) |
| 0.34 | 1 | [Illustration](spark-illustration.md) |
| 0.34 | 1 | [Image](spark-image.md) |
| 0.34 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.35 | 1 | [SparkSelectionCard](spark-sparkselectioncard.md) |
| 0.35 | 1 | [NavigationRail](spark-navigationrail.md) |
| 0.35 | 1 | [Ai](spark-ai.md) |
| 0.35 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.35 | 1 | [SparkTag](spark-sparktag.md) |
| 0.35 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.35 | 1 | [BackTop](../ant-design-ant-design/antd-components-float-button-backtop-backtop.md) |
| 0.35 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.35 | 1 | [Card](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |
| 0.35 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.35 | 1 | [FileUploadPattern](spark-fileuploadpattern.md) |
| 0.35 | 1 | [ElevatedCard](spark-elevatedcard.md) |
| 0.35 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.35 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.36 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.36 | 1 | [OverrideProvider](../ant-design-ant-design/antd-overrideprovider.md) |
| 0.36 | 1 | [Horizontal](spark-horizontal.md) |
| 0.36 | 1 | [ChipSelectable](spark-chipselectable.md) |
| 0.36 | 1 | [SparkTenantTheme](spark-core-sparktenanttheme.md) |
| 0.36 | 1 | [SparkUserAvatar](spark-sparkuseravatar.md) |
| 0.36 | 1 | [ButtonGroup](spark-catalog-buttongroup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/snackbars/Snackbar.kt`
- Read on 2026-12-02
- Fingerprint `80e05a1c8946`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
