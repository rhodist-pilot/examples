---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/icons/IconDemoScreen.kt:IconDemoScreen
name: IconDemoScreen
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 61.71
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9667
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.3334
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - input-documentation
  - loading-state-handling
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/dialog/modal/ModalSample.kt:MainButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/dialog/modal/ModalSample.kt:SupportButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/modal/ModalConfigurator.kt:MainButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/modal/ModalConfigurator.kt:SupportButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/navigation/AssistContent.kt:ChangeSelectedNavControllerOnPageChange
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 015fcba976a5
---

# IconDemoScreen

[← all components](../../README.md) · 61.7 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title IconDemoScreen
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["IconDemoScreen"]{1.000, 1.000, 0.071, 0.000, 0.333, 0.967, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 97% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, contentPadding, pagerState, navigationMode. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SharedTransitionLayout
├─ ChangeSelectedNavControllerOnPageChange
└─ NavHostSpark
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ChangeSelectedNavControllerOnPageChange](spark-catalog-changeselectednavcontrolleronpagechange.md) | — | 60.2 |
| [NavHostSpark](spark-catalog-navhostspark.md) | — | 67.2 |
| SharedTransitionLayout | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title IconDemoScreen
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    IconDemoScreen: [0.93, 0.50] radius: 8, color: #1a7f37
    MainButton · spark-catalog +1 tied: [0.82, 0.58]
    MainButton · spark-catalog +1 tied: [0.67, 0.59]
    ChangeSelectedNavControllerOnPageChange: [0.36, 0.48]
    MonitorPagerChanges: [0.35, 0.43]
    Spacer: [0.33, 0.62]
    ContextMenuTrigger: [0.11, 0.50]
    ChipDashed: [0.08, 0.90]
    Spinner: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 2 | [MainButton · spark-catalog](spark-catalog-catalog-examples-samples-dialog-modal-modalsample-9ccf9745-mainbutton.md), [SupportButton · spark-catalog](spark-catalog-catalog-examples-samples-dialog-modal-modalsample-9ccf9745-supportbutton.md) |
| 0.15 | 2 | [MainButton · spark-catalog](spark-catalog-configurator-samples-modal-modalconfigurator-1eca462f-mainbutton.md), [SupportButton · spark-catalog](spark-catalog-configurator-samples-modal-modalconfigurator-1eca462f-supportbutton.md) |
| 0.17 | 1 | [ChangeSelectedNavControllerOnPageChange](spark-catalog-changeselectednavcontrolleronpagechange.md) |
| 0.17 | 1 | [MonitorPagerChanges](spark-catalog-monitorpagerchanges.md) |
| 0.18 | 1 | [Spacer](spark-core-spacer.md) |
| 0.19 | 1 | [ContextMenuTrigger](../mui-base-ui/base-ui-react-contextmenutrigger.md) |
| 0.20 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.20 | 1 | [Spinner](spark-spinner.md) |
| 0.20 | 1 | [FileUploadPreviewImageViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewimageviewer.md) |
| 0.20 | 1 | [SnackbarHost](spark-snackbarhost.md) |
| 0.20 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.20 | 1 | [TabGroup](spark-tabgroup.md) |
| 0.21 | 1 | [ConfirmDialogWrapper](../ant-design-ant-design/antd-confirmdialogwrapper.md) |
| 0.21 | 1 | [ScrollAreaViewport](../mui-base-ui/base-ui-react-scrollareaviewport.md) |
| 0.21 | 1 | [SparkUIIcon](../leboncoin-spark-ios/spark-sparkuiicon.md) |
| 0.21 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.21 | 1 | [ToastRoot](../mui-base-ui/base-ui-react-toastroot.md) |
| 0.21 | 1 | [Badge](spark-badge.md) |
| 0.21 | 1 | [ConfiguratorComponentsScreen](spark-catalog-configuratorcomponentsscreen.md) |
| 0.21 | 1 | [Progressbar](spark-progressbar.md) |
| 0.21 | 1 | [TrackScrollJank](spark-catalog-trackscrolljank.md) |
| 0.21 | 1 | [LinearProgressIndicatorIndeterminate](spark-linearprogressindicatorindeterminate.md) |
| 0.22 | 1 | [NumberFieldScrubArea](../mui-base-ui/base-ui-react-numberfieldscrubarea.md) |
| 0.22 | 1 | [NavHostSpark](spark-catalog-navhostspark.md) |
| 0.22 | 1 | [CircularProgressIndicator](spark-circularprogressindicator.md) |
| 0.22 | 1 | [LinearProgressIndicator](spark-linearprogressindicator.md) |
| 0.22 | 1 | [IconExampleScreen](spark-catalog-iconexamplescreen.md) |
| 0.23 | 1 | [Illustration](spark-illustration.md) |
| 0.23 | 1 | [PopoverContent](../huntabyte-bits-ui/docs-popovercontent.md) |
| 0.23 | 2 | [PropsBindableBadge](../huntabyte-bits-ui/docs-propsbindablebadge.md), [PropsRequiredBadge](../huntabyte-bits-ui/docs-propsrequiredbadge.md) |
| 0.23 | 7 | [AccordionHeader](../mui-base-ui/base-ui-react-accordionheader.md), [ComboboxArrow](../mui-base-ui/base-ui-react-comboboxarrow.md), [ComboboxBackdrop](../mui-base-ui/base-ui-react-comboboxbackdrop.md), [ComboboxIcon](../mui-base-ui/base-ui-react-comboboxicon.md), [ComboboxInputGroup](../mui-base-ui/base-ui-react-comboboxinputgroup.md), [ComboboxLabel](../mui-base-ui/base-ui-react-comboboxlabel.md) and 1 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/icons/IconDemoScreen.kt`
- Read on 2026-12-02
- Fingerprint `015fcba976a5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
