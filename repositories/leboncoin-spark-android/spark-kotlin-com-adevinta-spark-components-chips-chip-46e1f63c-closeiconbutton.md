---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt:CloseIconButton
name: CloseIconButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 76.97
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 0.8333
  composition: 0.375
  dependencies: 1
  documentation: 0.5
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.5556
  versioning: null
findings: 10
failing:
  - color-tokens
  - component-description
  - composed-content
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - small-files
  - style-overrides
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/component/ComponentItem.kt:ComponentItemWidthPreview
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt:CloseIconButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/scenarios/components/IconButtonScenarios.kt:IconButtonBellShakeScenario
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/Internal/TextFieldClearButton.swift:TextFieldClearButton
  - ant-design/x#es/sender/components/TextArea.js:TextArea
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 72b1d4152bc0
---

# CloseIconButton

[← all components](../../README.md) · 77.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title CloseIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CloseIconButton"]{1.000, 0.556, 0.800, 0.500, 0.892, 0.333, 0.833, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 3 of 4 | 56%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 83% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onClose, enabled, onCloseLabel. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1796 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
AnimatedVisibility
└─ Icon             clickable onClick  ·  disabled="(dynamic)"  ·  onClick="(dynamic)"  ·  2 styles
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| AnimatedVisibility | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title CloseIconButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CloseIconButton · spark: [0.93, 0.50] radius: 8, color: #1a7f37
    ComponentItemWidthPreview: [0.82, 0.31]
    CloseIconButton · spark: [0.51, 0.50]
    IconButtonBellShakeScenario: [0.31, 0.10]
    TextFieldClearButton: [0.31, 0.12]
    TextArea: [0.22, 0.35]
    ButtonImageView: [0.22, 0.12]
    AspectRatioDemo: [0.08, 0.18]
    TextFieldIcon: [0.08, 0.53]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [ComponentItemWidthPreview](spark-catalog-componentitemwidthpreview.md) |
| 0.33 | 1 | [CloseIconButton · spark](spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) |
| 0.34 | 1 | [IconButtonBellShakeScenario](spark-catalog-iconbuttonbellshakescenario.md) |
| 0.34 | 1 | [TextFieldClearButton](../leboncoin-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) |
| 0.35 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.35 | 1 | [ButtonImageView](../leboncoin-spark-ios/sparkcomponentbutton-buttonimageview.md) |
| 0.36 | 1 | [AspectRatioDemo](../huntabyte-bits-ui/docs-aspectratiodemo.md) |
| 0.36 | 1 | [TextFieldIcon](spark-textfieldicon.md) |
| 0.36 | 1 | [FileUploadPreviewWebViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewwebviewer.md) |
| 0.37 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slider-page-page.md) |
| 0.37 | 1 | [PreviewFileClearButton](spark-previewfileclearbutton.md) |
| 0.37 | 1 | [DismissIcon](spark-dismissicon.md) |
| 0.37 | 1 | [TableColumnResizer](../leboncoin-spark-web/spark-ui-components-tablecolumnresizer.md) |
| 0.37 | 1 | [FocusSentinel](../tailwindlabs-headlessui/headlessui-react-focussentinel.md) |
| 0.37 | 5 | [CustomItemsDropdown · spark-catalog](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-customitemsdropdown.md), [CustomItemsDropdown · spark-catalog](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-customitemsdropdown.md), [MultiSelectDropdown](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-multiselectdropdown.md), [SingleSelectDropdown · spark-catalog](spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-singleselectdropdown.md), [SingleSelectDropdown · spark-catalog](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-singleselectdropdown.md) |
| 0.37 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](spark-catalog-navigationtrackingsideeffect.md) |
| 0.37 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.37 | 1 | [DropdownMenuDemoTransition](../huntabyte-bits-ui/docs-dropdownmenudemotransition.md) |
| 0.37 | 1 | [SparkCircularProgressIndicator](spark-sparkcircularprogressindicator.md) |
| 0.37 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.37 | 2 | [DialogOpenOnMountTest](../sveltejs-kit/tests-dialogopenonmounttest.md), [PopoverDemoTransition](../huntabyte-bits-ui/docs-popoverdemotransition.md) |
| 0.37 | 1 | [ToggleGroupDemo](../huntabyte-bits-ui/docs-togglegroupdemo.md) |
| 0.38 | 2 | [Checkbox](spark-checkbox.md), [Standalone](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.38 | 1 | [CollapsibleReplacementTest](../sveltejs-kit/tests-collapsiblereplacementtest.md) |
| 0.38 | 1 | [TooltipDemoTransition](../huntabyte-bits-ui/docs-tooltipdemotransition.md) |
| 0.38 | 1 | [BadgeIntentPreview](spark-badgeintentpreview.md) |
| 0.38 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.38 | 2 | [DialogForm](../leboncoin-spark-web/spark-dialogform.md), [DrawerForm](../leboncoin-spark-web/spark-drawerform.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt`
- Read on 2026-12-02
- Fingerprint `72b1d4152bc0`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
