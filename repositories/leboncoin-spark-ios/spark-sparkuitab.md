---
component: leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/UIKit/Public/SparkUITab.swift:SparkUITab
name: SparkUITab
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 88.43
dimensions:
  accessibility: 1
  api-design: 0.9583
  code-quality: 0.9495
  composition: 1
  dependencies: 1
  documentation: 0.7857
  i18n: 0.6
  performance: 1
  resilience: 0.375
  security: 1
  testing: 0.6769
  token-compliance: 1
  versioning: 1
findings: 7
failing:
  - edge-case-coverage
  - error-containment
  - interaction-tests
  - loading-state-handling
  - small-files
  - text-overflow-handling
  - usage-examples
similar:
  - leboncoin/spark-ios#.claude/skills/spark-component-snapshots-testing/template/code/SparkUIXXX.swift:SparkUIXXX
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/Deprecated/UIKit/TabUIView.swift:TabUIView
  - leboncoin/spark-ios#Modules/Components/Slider/Sources/Core/View/UIKit/SparkUISlider.swift:SparkUISlider
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/Addons/View/UIKit/TextFieldAddonsUIView.swift:TextFieldAddonsUIView
  - leboncoin/spark-ios#Modules/Components/SelectionControls/Sources/Core/Components/RadioButton/View/UIKit/SparkUIRadioButton.swift:SparkUIRadioButton
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 28c93aa99928
---

# SparkUITab

[← all components](../../README.md) · 88.4 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUITab
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUITab"]{1.000, 1.000, 0.958, 0.786, 0.677, 1.000, 0.950, 1.000, 0.600, 0.375, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 96% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 3 of 5 | 68% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 95% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 60% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| File size | Code Quality | 70% | The component is small enough to read in one sitting. | The component is 482 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIControl          identifier="(dynamic)"  ·  isEnabled="(dynamic)"  ·  text="(dynamic)"
├─ UIView
├─ UIScrollView
│  └─ UIStackView
├─ UIStackView
└─ UIView          isHidden="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **UIControl** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [SparkUIXXX](spark-snapshots-testing-template-code-sparkuixxx-5040afc4-sparkuixxx.md) | identical |

## How it compares

```mermaid
quadrantChart
    title SparkUITab
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUITab +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    TabUIView: [0.82, 0.22]
    SparkUISlider: [0.51, 0.22]
    TextFieldAddonsUIView: [0.45, 0.10]
    SparkUIRadioButton: [0.40, 0.25]
    SparkUITextLink: [0.38, 0.16]
    SparkUICheckbox: [0.21, 0.19]
    CheckboxGroupUIView: [0.21, 0.26]
    ProgressTrackerUIControl: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [SparkUIXXX](spark-snapshots-testing-template-code-sparkuixxx-5040afc4-sparkuixxx.md) |
| 0.25 | 1 | [TabUIView](spark-tabuiview.md) |
| 0.27 | 1 | [SparkUISlider](spark-sparkuislider.md) |
| 0.27 | 1 | [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) |
| 0.28 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.28 | 1 | [SparkUITextLink](spark-sparkuitextlink.md) |
| 0.29 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.29 | 1 | [CheckboxGroupUIView](spark-checkboxgroupuiview.md) |
| 0.30 | 1 | [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) |
| 0.30 | 1 | [SparkUIChip](spark-sparkuichip.md) |
| 0.31 | 1 | [SparkUICard](spark-sparkuicard.md) |
| 0.31 | 1 | [PasswordToggleFieldToggle](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) |
| 0.32 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.33 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.33 | 1 | [SliderHandleUIControlDeprecated](spark-sliderhandleuicontroldeprecated.md) |
| 0.33 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.34 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.34 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.34 | 1 | [CheckboxUIView](spark-checkboxuiview.md) |
| 0.34 | 1 | [SparkUIButton](spark-sparkuibutton.md) |
| 0.35 | 1 | [Toggle](../radix-ui-primitives/radix-ui-react-toggle-toggle.md) |
| 0.35 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.36 | 1 | [TabSegmentUIControl](spark-tabsegmentuicontrol.md) |
| 0.36 | 1 | [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) |
| 0.36 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.36 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.37 | 1 | [ButtonMainUIView](spark-buttonmainuiview.md) |
| 0.37 | 1 | [NzTextCopy](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) |
| 0.37 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.37 | 1 | [MicroAnimationContentUIView](spark-microanimationcontentuiview.md) |
| 0.38 | 1 | [FormSubmit](../radix-ui-primitives/radix-ui-react-form-formsubmit.md) |
| 0.38 | 1 | [Surface](../leboncoin-spark-android/spark-core-surface.md) |
| 0.38 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.38 | 1 | [ZoomableImageView](spark-zoomableimageview.md) |
| 0.38 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.38 | 1 | [IconDemoScreen](../leboncoin-spark-android/spark-catalog-icondemoscreen.md) |
| 0.38 | 1 | [SparkUIIcon](spark-sparkuiicon.md) |
| 0.39 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.39 | 1 | [MenuTrigger](../acme-design-system/fixture-feature-barrel-compound-menutrigger.md) |
| 0.39 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |

## Where these numbers came from

- Source: `Modules/Components/Tab/Sources/Core/View/UIKit/Public/SparkUITab.swift`
- Read on 2026-12-02
- Fingerprint `28c93aa99928`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
