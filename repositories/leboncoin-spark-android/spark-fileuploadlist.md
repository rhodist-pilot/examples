---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/fileupload/FileUploadList.kt:FileUploadList
name: FileUploadList
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: 5.1.0
score: 84.81
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.3571
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: 1
findings: 7
failing:
  - component-description
  - composed-content
  - few-runtime-dependencies
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/tabbar/CatalogTabBar.kt:CatalogTabs
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/CheckBox.kt:CheckboxCardStates
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/snackbars/Snackbar.kt:SnackBarContent
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/ComponentsScreen.kt:ComponentsListScreen
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/SparkToggleLabelledContainer.kt:SparkToggleLabelledContainer
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: a874cb7aaef5
---

# FileUploadList

[← all components](../../README.md) · 84.8 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title FileUploadList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["FileUploadList"]{1.000, 1.000, 0.357, 0.892, 0.333, 1.000, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 2 of 2 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 2 of 6 | 36%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
AnimatedVisibility
└─ Column           2 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Column** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| AnimatedVisibility | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [MultipleFilesConcatenatedExample](spark-catalog-multiplefilesconcatenatedexample.md) | 60.3 |
| [MultipleFilesReplacedExample](spark-catalog-multiplefilesreplacedexample.md) | 60.3 |
| [FileUploadMultipleSamples](spark-fileuploadmultiplesamples.md) | 79.4 |

## How it compares

```mermaid
quadrantChart
    title FileUploadList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FileUploadList: [0.93, 0.50] radius: 8, color: #1a7f37
    CatalogTabs: [0.82, 0.19]
    CheckboxCardStates: [0.49, 0.47]
    SnackBarContent: [0.27, 0.43]
    ComponentsListScreen: [0.19, 0.10]
    SparkToggleLabelledContainer: [0.16, 0.47]
    Autofill: [0.16, 0.27]
    HomeTabBar: [0.09, 0.15]
    DropdownEnum: [0.08, 0.20]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [CatalogTabs](spark-catalog-catalogtabs.md) |
| 0.37 | 1 | [CheckboxCardStates](spark-checkboxcardstates.md) |
| 0.38 | 1 | [SnackBarContent](spark-snackbarcontent.md) |
| 0.39 | 1 | [ComponentsListScreen](spark-catalog-adevinta-spark-catalog-examples-componentsscreen-7a753385-componentslistscreen.md) |
| 0.39 | 1 | [SparkToggleLabelledContainer](spark-sparktogglelabelledcontainer.md) |
| 0.39 | 1 | [Autofill](spark-core-autofill.md) |
| 0.39 | 1 | [HomeTabBar](spark-catalog-hometabbar.md) |
| 0.39 | 1 | [DropdownEnum](spark-catalog-dropdownenum.md) |
| 0.39 | 1 | [ComponentsScreen](spark-catalog-componentsscreen.md) |
| 0.40 | 1 | [StatusButtonGroup](spark-catalog-statusbuttongroup.md) |
| 0.40 | 1 | [ConfigedSegmentedControl](spark-catalog-configedsegmentedcontrol.md) |
| 0.40 | 1 | [RepeatOnLongPress](spark-repeatonlongpress.md) |
| 0.40 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.40 | 1 | [FileUploadComponentView](../leboncoin-spark-ios/sparkdemo-fileuploadcomponentview.md) |
| 0.40 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.40 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.40 | 1 | [ComponentItem](spark-catalog-componentitem.md) |
| 0.40 | 1 | [ToggleBar](../tusen-ai-naive-ui/naive-ui-togglebar.md) |
| 0.40 | 1 | [Spacer](spark-core-spacer.md) |
| 0.40 | 1 | [PreviewFile](spark-previewfile.md) |
| 0.41 | 1 | [Progressbar](spark-progressbar.md) |
| 0.41 | 1 | [CircularProgressIndicator](spark-circularprogressindicator.md) |
| 0.41 | 1 | [NzColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcolorblock.md) |
| 0.41 | 1 | [IconPickerDialog](spark-catalog-iconpickerdialog.md) |
| 0.41 | 1 | [LinearProgressIndicator](spark-linearprogressindicator.md) |
| 0.41 | 1 | [Picker](../ng-zorro-ng-zorro-antd/ng-zorro-antd-picker.md) |
| 0.41 | 1 | [RatingDisplay](spark-ratingdisplay.md) |
| 0.41 | 1 | [Indicator · spark](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.41 | 1 | [OutlinedBorderContainerBox](spark-outlinedbordercontainerbox.md) |
| 0.41 | 2 | [Checkbox](spark-checkbox.md), [Standalone](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.41 | 1 | [ConfiguratorComponentsScreen](spark-catalog-configuratorcomponentsscreen.md) |
| 0.41 | 1 | [SingleExampleShowcase](catalog-singleexampleshowcase.md) |
| 0.41 | 1 | [ButtonGroup](spark-catalog-buttongroup.md) |
| 0.41 | 1 | [AppIcon](spark-catalog-appicon.md) |
| 0.41 | 1 | [OnlineIndicator](spark-onlineindicator.md) |
| 0.41 | 1 | [NzCountdown](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcountdown.md) |
| 0.41 | 1 | [Snackbar](spark-snackbar.md) |
| 0.41 | 1 | [CdkVirtualScrollViewport](../angular-components/angular-cdk-cdkvirtualscrollviewport.md) |
| 0.42 | 1 | [Indicator · spark](spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/fileupload/FileUploadList.kt`
- Read on 2026-12-04
- Fingerprint `a874cb7aaef5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
