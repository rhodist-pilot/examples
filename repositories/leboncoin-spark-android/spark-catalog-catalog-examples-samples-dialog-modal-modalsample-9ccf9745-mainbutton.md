---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/dialog/modal/ModalSample.kt:MainButton
name: MainButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 65.33
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.95
  composition: 0.75
  dependencies: 1
  documentation: 0.375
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
  - few-todos
  - input-documentation
  - loading-state-handling
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/dialog/modal/ModalSample.kt:SupportButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/modal/ModalConfigurator.kt:MainButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/modal/ModalConfigurator.kt:SupportButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/icons/IconDemoScreen.kt:IconDemoScreen
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/ChipDashed.kt:ChipDashed
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: b6b9cb6ba688
---

# MainButton

[← all components](../../README.md) · 65.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title MainButton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MainButton"]{1.000, 1.000, 0.375, 0.000, 0.333, 0.950, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 3 | 100% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 95% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, coroutineScope, snackbarHostState. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Deferred work | Code Quality | 40% | The component's source records little deferred work in comments. | Resolve or file issues for the 3 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [SupportButton](spark-catalog-catalog-examples-samples-dialog-modal-modalsample-9ccf9745-supportbutton.md) | identical |

## How it compares

```mermaid
quadrantChart
    title MainButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MainButton · spark-catalog +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    MainButton · spark-catalog +1 tied: [0.82, 0.54]
    IconDemoScreen: [0.29, 0.44]
    ChipDashed: [0.20, 0.90]
    IconExampleScreen: [0.18, 0.36]
    ContextMenuTrigger: [0.16, 0.43]
    ComponentAnatomy: [0.13, 0.36]
    CodeHighlighter: [0.12, 0.50]
    ChangeSelectedNavControllerOnPageChange: [0.08, 0.41]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [SupportButton · spark-catalog](spark-catalog-catalog-examples-samples-dialog-modal-modalsample-9ccf9745-supportbutton.md) |
| 0.06 | 2 | [MainButton · spark-catalog](spark-catalog-configurator-samples-modal-modalconfigurator-1eca462f-mainbutton.md), [SupportButton · spark-catalog](spark-catalog-configurator-samples-modal-modalconfigurator-1eca462f-supportbutton.md) |
| 0.14 | 1 | [IconDemoScreen](spark-catalog-icondemoscreen.md) |
| 0.15 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.15 | 1 | [IconExampleScreen](spark-catalog-iconexamplescreen.md) |
| 0.15 | 1 | [ContextMenuTrigger](../mui-base-ui/base-ui-react-contextmenutrigger.md) |
| 0.16 | 1 | [ComponentAnatomy](../shoelace-style-webawesome/awesome-me-webawesome-componentanatomy.md) |
| 0.16 | 1 | [CodeHighlighter](../ant-design-x/ant-design-x-codehighlighter.md) |
| 0.17 | 1 | [ChangeSelectedNavControllerOnPageChange](spark-catalog-changeselectednavcontrolleronpagechange.md) |
| 0.17 | 1 | [MonitorPagerChanges](spark-catalog-monitorpagerchanges.md) |
| 0.18 | 1 | [NavHostSpark](spark-catalog-navhostspark.md) |
| 0.18 | 2 | [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md), [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md) |
| 0.18 | 5 | [LegacyClient](../sveltejs-svelte/svelte-legacyclient.md), [LegacyServer](../sveltejs-svelte/svelte-legacyserver.md), [Migrate](../sveltejs-svelte/svelte-migrate.md), [Print](../sveltejs-svelte/svelte-print.md), [Server](../sveltejs-svelte/svelte-server.md) |
| 0.18 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.19 | 1 | [LoadingBar](../tusen-ai-naive-ui/naive-ui-loadingbar.md) |
| 0.19 | 1 | [FileUploadPreviewImageViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewimageviewer.md) |
| 0.19 | 1 | [SparkTabGroup](spark-sparktabgroup.md) |
| 0.19 | 1 | [Spacer](spark-core-spacer.md) |
| 0.20 | 1 | [CompositeItem](../floating-ui-floating-ui/floating-ui-react-compositeitem.md) |
| 0.20 | 1 | [SwitchCardPreviewContent](spark-switchcardpreviewcontent.md) |
| 0.20 | 1 | [FileUploadPattern](spark-fileuploadpattern.md) |
| 0.20 | 13 | [AccordionHeader](../mui-base-ui/base-ui-react-accordionheader.md), [ComboboxArrow](../mui-base-ui/base-ui-react-comboboxarrow.md), [ComboboxBackdrop](../mui-base-ui/base-ui-react-comboboxbackdrop.md), [ComboboxIcon](../mui-base-ui/base-ui-react-comboboxicon.md), [ComboboxInputGroup](../mui-base-ui/base-ui-react-comboboxinputgroup.md), [ComboboxLabel](../mui-base-ui/base-ui-react-comboboxlabel.md) and 7 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 13. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/dialog/modal/ModalSample.kt`
- Read on 2026-12-02
- Fingerprint `b6b9cb6ba688`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
