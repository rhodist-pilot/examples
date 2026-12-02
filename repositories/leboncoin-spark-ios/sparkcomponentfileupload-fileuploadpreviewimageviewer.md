---
component: leboncoin/spark-ios#Modules/Components/FileUpload/Sources/Core/Components/Preview/View/Internal/Viewer/FileUploadPreviewImageViewer.swift:FileUploadPreviewImageViewer
name: FileUploadPreviewImageViewer
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 76.46
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2857
  i18n: null
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.54
  token-compliance: 1
  versioning: 1
findings: 9
failing:
  - accessibility-tests
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - input-documentation
  - loading-state-handling
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/navigation/AssistContent.kt:ChangeSelectedNavControllerOnPageChange
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/util/JankStatsExtensions.kt:TrackScrollJank
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/icons/IconDemoScreen.kt:MonitorPagerChanges
  - sveltejs/svelte#src/legacy/legacy-client.js:LegacyClient
  - sveltejs/svelte#src/legacy/legacy-server.js:LegacyServer
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 50b51df20774
---

# FileUploadPreviewImageViewer

[← all components](../../README.md) · 76.5 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FileUploadPreviewImageViewer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["FileUploadPreviewImageViewer"]{1.000, 0.750, 0.286, 0.540, 1.000, 1.000, 1.000, 0.500, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 50% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: url. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ImageViewRepresentable
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ImageViewRepresentable | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [FileUploadPreviewFileViewer](sparkcomponentfileupload-fileuploadpreviewfileviewer.md) | 67.3 |

## How it compares

```mermaid
quadrantChart
    title FileUploadPreviewImageViewer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FileUploadPreviewImageViewer: [0.93, 0.50] radius: 8, color: #1a7f37
    ChangeSelectedNavControllerOnPageChange: [0.82, 0.23]
    TrackScrollJank: [0.71, 0.19]
    MonitorPagerChanges: [0.49, 0.18]
    LegacyClient +4 tied: [0.37, 0.10]
    FileUploadPreviewPDFViewer +2 tied: [0.22, 0.44]
    StepperAnimateScenario +1 tied: [0.14, 0.14]
    AccordionDemoMultiple +2 tied: [0.11, 0.36]
    ButtonDemo: [0.08, 0.20]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.08 | 1 | [ChangeSelectedNavControllerOnPageChange](../leboncoin-spark-android/spark-catalog-changeselectednavcontrolleronpagechange.md) |
| 0.09 | 1 | [TrackScrollJank](../leboncoin-spark-android/spark-catalog-trackscrolljank.md) |
| 0.11 | 1 | [MonitorPagerChanges](../leboncoin-spark-android/spark-catalog-monitorpagerchanges.md) |
| 0.11 | 5 | [LegacyClient](../sveltejs-svelte/svelte-legacyclient.md), [LegacyServer](../sveltejs-svelte/svelte-legacyserver.md), [Migrate](../sveltejs-svelte/svelte-migrate.md), [Print](../sveltejs-svelte/svelte-print.md), [Server](../sveltejs-svelte/svelte-server.md) |
| 0.12 | 3 | [FileUploadPreviewPDFViewer](sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.13 | 2 | [StepperAnimateScenario](../leboncoin-spark-android/spark-catalog-stepperanimatescenario.md), [StepperInputAnimateScenario](../leboncoin-spark-android/spark-catalog-stepperinputanimatescenario.md) |
| 0.13 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.13 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.14 | 1 | [CodeHighlighter](../ant-design-x/ant-design-x-codehighlighter.md) |
| 0.14 | 1 | [CatchAllPage](../tailwindlabs-headlessui/playground-react-catchallpage.md) |
| 0.14 | 2 | [App · next](../vercel-next-js/next-app.md), [App · next](../vercel-next-js/next-app.md) |
| 0.14 | 1 | [DropdownMenuDemoTransition](../huntabyte-bits-ui/docs-dropdownmenudemotransition.md) |
| 0.15 | 1 | [TeleportStub](../vuejs-test-utils/vue-test-utils-teleportstub.md) |
| 0.15 | 2 | [DialogOpenOnMountTest](../sveltejs-kit/tests-dialogopenonmounttest.md), [PopoverDemoTransition](../huntabyte-bits-ui/docs-popoverdemotransition.md) |
| 0.15 | 1 | [ToggleGroupDemo](../huntabyte-bits-ui/docs-togglegroupdemo.md) |
| 0.16 | 1 | [TooltipDemoTransition](../huntabyte-bits-ui/docs-tooltipdemotransition.md) |
| 0.16 | 2 | [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md), [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md) |
| 0.16 | 1 | [AspectRatioDemo](../huntabyte-bits-ui/docs-aspectratiodemo.md) |
| 0.16 | 1 | [DefaultRenderEmpty](../ant-design-ant-design/antd-defaultrenderempty.md) |
| 0.16 | 1 | [HomeToolbar](../huntabyte-bits-ui/docs-hometoolbar.md) |
| 0.16 | 1 | [SwitchCardPreviewContent](../leboncoin-spark-android/spark-switchcardpreviewcontent.md) |
| 0.17 | 1 | [IconExampleScreen](../leboncoin-spark-android/spark-catalog-iconexamplescreen.md) |
| 0.17 | 1 | [DropdownMenuInitiallyOpenTest](../sveltejs-kit/tests-dropdownmenuinitiallyopentest.md) |
| 0.17 | 5 | [AppCss](../huntabyte-bits-ui/docs-appcss.md), [Fragment](../sveltejs-svelte/svelte-fragment.md), [IsUsingKeyboardTest](../sveltejs-kit/tests-isusingkeyboardtest.md), [Legacy](../sveltejs-svelte/svelte-legacy.md), [PortalWrapper](../react-component-util/rc-component-util-portalwrapper.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/FileUpload/Sources/Core/Components/Preview/View/Internal/Viewer/FileUploadPreviewImageViewer.swift`
- Read on 2026-12-02
- Fingerprint `50b51df20774`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
