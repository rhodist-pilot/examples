---
component: leboncoin/spark-ios#Modules/Components/FileUpload/Sources/Core/Components/Preview/View/Internal/FileUploadPreviewFileViewer.swift:FileUploadPreviewFileViewer
name: FileUploadPreviewFileViewer
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 67.27
dimensions:
  accessibility: 0.3333
  api-design: 0.75
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2857
  i18n: null
  performance: 1
  resilience: null
  security: 1
  testing: 0.4154
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - input-documentation
  - input-naming
  - interaction-tests
  - keyboard-operability
  - semantic-elements
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ColorSchemeConfigurationItemView.swift:ColorSchemeConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/ToggleConfigurationItemView.swift:ToggleConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/SliderConfigurationItemView.swift:SliderConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ColorTokensConfigurationItemView.swift:ColorTokensConfigurationItemView
  - huntabyte/bits-ui#docs/src/lib/components/demos/checkbox-demo-custom.svelte:CheckboxDemoCustom
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: a31ba6c56e51
---

# FileUploadPreviewFileViewer

[← all components](../../README.md) · 67.3 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FileUploadPreviewFileViewer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["FileUploadPreviewFileViewer"]{0.333, 1.000, 0.750, 0.286, 0.415, 1.000, 1.000, 1.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 · 1 could not be checked | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 75% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: fileDetails, filename, isPresented. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: isPresented (ref). |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 3 deep: 1 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
NavigationView
└─ ZStack
   ├─ FileUploadPreviewImageViewer  when self.fileDetails.previewViewerType is 'image'
   ├─ FileUploadPreviewVideoViewer  when self.fileDetails.previewViewerType is 'video'
   ├─ FileUploadPreviewPDFViewer    when self.fileDetails.previewViewerType is 'pdf'
   └─ FileUploadPreviewWebViewer    when self.fileDetails.previewViewerType is 'webview'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **ZStack** — Interactive, with no accessible name.
- (!) **ZStack** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [FileUploadPreviewImageViewer](sparkcomponentfileupload-fileuploadpreviewimageviewer.md) | — | 76.5 |
| [FileUploadPreviewPDFViewer](sparkcomponentfileupload-fileuploadpreviewpdfviewer.md) | — | 78.2 |
| [FileUploadPreviewVideoViewer](sparkcomponentfileupload-fileuploadpreviewvideoviewer.md) | — | 78.2 |
| [FileUploadPreviewWebViewer](sparkcomponentfileupload-fileuploadpreviewwebviewer.md) | — | 78.2 |

## How it compares

```mermaid
quadrantChart
    title FileUploadPreviewFileViewer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FileUploadPreviewFileViewer: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorSchemeConfigurationItemView: [0.82, 0.90]
    ToggleConfigurationItemView: [0.74, 0.77]
    SliderConfigurationItemView: [0.36, 0.65]
    ColorTokensConfigurationItemView: [0.31, 0.59]
    CheckboxDemoCustom: [0.20, 0.28]
    SwitchDemoCustom: [0.18, 0.29]
    ProgressTrackerHorizontalView +1 tied: [0.16, 0.76]
    TextareaGroup.ClearButton: [0.08, 0.67]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) |
| 0.28 | 1 | [ToggleConfigurationItemView](sparkdemo-toggleconfigurationitemview.md) |
| 0.30 | 1 | [SliderConfigurationItemView](sparkdemo-sliderconfigurationitemview.md) |
| 0.31 | 1 | [ColorTokensConfigurationItemView](sparkdemo-colortokensconfigurationitemview.md) |
| 0.31 | 1 | [CheckboxDemoCustom](../huntabyte-bits-ui/docs-checkboxdemocustom.md) |
| 0.31 | 1 | [SwitchDemoCustom](../huntabyte-bits-ui/docs-switchdemocustom.md) |
| 0.31 | 2 | [ProgressTrackerHorizontalView](sparkcomponentprogresstracker-progresstrackerhorizontalview.md), [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md) |
| 0.32 | 1 | [TextareaGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-textareagroup-clearbutton.md) |
| 0.32 | 1 | [Dropdown.Divider](../leboncoin-spark-web/spark-ui-components-dropdown-divider.md) |
| 0.32 | 1 | [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) |
| 0.32 | 4 | [AlertDialog.Description](../leboncoin-spark-web/spark-ui-components-alertdialog-description.md), [CheckboxIndicator](../leboncoin-spark-web/spark-ui-components-checkboxindicator.md), [Dialog.Description](../leboncoin-spark-web/spark-ui-components-dialog-description.md), [Drawer.Description](../leboncoin-spark-web/spark-ui-components-drawer-description.md) |
| 0.33 | 2 | [Popover.Anchor](../leboncoin-spark-web/spark-ui-components-popover-anchor.md), [Popover.Trigger](../leboncoin-spark-web/spark-ui-components-popover-trigger.md) |
| 0.33 | 1 | [LightSwitch](../huntabyte-bits-ui/docs-lightswitch.md) |
| 0.33 | 1 | [Popover.Content](../leboncoin-spark-web/spark-ui-components-popover-content.md) |
| 0.33 | 2 | [Chip.Content](../leboncoin-spark-web/spark-ui-components-chip-content.md), [ChipIcon](../leboncoin-spark-web/spark-ui-components-chipicon.md) |
| 0.33 | 1 | [TextFieldConfigurationItemView](sparkdemo-textfieldconfigurationitemview.md) |
| 0.33 | 1 | [SegmentedGauge.Track](../leboncoin-spark-web/spark-ui-components-segmentedgauge-track.md) |
| 0.33 | 2 | [InputGroup.LeadingAddon](../leboncoin-spark-web/spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](../leboncoin-spark-web/spark-ui-components-inputgroup-trailingaddon.md) |
| 0.33 | 1 | [Accordion.ItemHeader](../leboncoin-spark-web/spark-ui-components-accordion-itemheader.md) |
| 0.33 | 1 | [HomeSwitch](../huntabyte-bits-ui/docs-homeswitch.md) |
| 0.33 | 1 | [Popover.CloseButton](../leboncoin-spark-web/spark-ui-components-popover-closebutton.md) |
| 0.33 | 1 | [AvatarDemo](../huntabyte-bits-ui/docs-avatardemo.md) |
| 0.34 | 1 | [SelectDemoCustomAnchor](../huntabyte-bits-ui/docs-selectdemocustomanchor.md) |
| 0.34 | 2 | [ContextMenuDemoTransition](../huntabyte-bits-ui/docs-contextmenudemotransition.md), [TooltipDemo](../huntabyte-bits-ui/docs-tooltipdemo.md) |
| 0.34 | 1 | [Combobox.Popover](../leboncoin-spark-web/spark-ui-components-combobox-popover.md) |
| 0.34 | 1 | [LinkPreviewDemoTransition](../huntabyte-bits-ui/docs-linkpreviewdemotransition.md) |
| 0.34 | 1 | [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) |
| 0.34 | 1 | [AlertDialog](../huntabyte-bits-ui/docs-alertdialog.md) |
| 0.34 | 1 | [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) |
| 0.34 | 3 | [AlertDialog.Overlay](../leboncoin-spark-web/spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](../leboncoin-spark-web/spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](../leboncoin-spark-web/spark-ui-components-chip-leadingicon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/FileUpload/Sources/Core/Components/Preview/View/Internal/FileUploadPreviewFileViewer.swift`
- Read on 2026-12-02
- Fingerprint `a31ba6c56e51`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
