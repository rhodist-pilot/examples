---
component: leboncoin/spark-ios#Modules/Components/Checkbox/Sources/Core/View/SwiftUI/CheckboxView.swift:CheckboxView
name: CheckboxView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 82.17
dimensions:
  accessibility: 0.75
  api-design: 0.75
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.5
  i18n: null
  performance: 1
  resilience: 0.75
  security: 1
  testing: 0.6154
  token-compliance: 1
  versioning: 1
findings: 7
failing:
  - button-name
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - input-naming
  - interaction-tests
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/SparkTextLink.swift:SparkTextLink
  - leboncoin/spark-web#packages/components/src/input/InputClearButton.tsx:InputGroup.ClearButton
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/Deprecated/ProgressBarView.swift:ProgressBarView
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxClearButton.tsx:Combobox.ClearButton
  - leboncoin/spark-web#packages/components/src/carousel/CarouselPageIndicator.tsx:Carousel.PageIndicator
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 44bce5c48c25
---

# CheckboxView

[← all components](../../README.md) · 82.2 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CheckboxView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["CheckboxView"]{0.750, 1.000, 0.750, 0.500, 0.615, 1.000, 1.000, 1.000, 0.750, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 · 1 could not be checked | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 75% |
| Documentation | 0.10 | 70% | 4 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 62% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 75% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: checkedImage (slot), selectionState (ref), viewModel (ref). |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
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

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Button   accessibilityIdentifier="(dynamic)"  ·  accessibilityValue="(dynamic)"  ·  trait.isSelected="false"
└─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Button** — Interactive, with no accessible name.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title CheckboxView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CheckboxView: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTextLink: [0.82, 0.70]
    InputGroup.ClearButton: [0.29, 0.59]
    ProgressBarView: [0.28, 0.82]
    Combobox.ClearButton: [0.24, 0.31]
    Carousel.PageIndicator: [0.14, 0.65]
    Avatar: [0.10, 0.10]
    SparkChip: [0.10, 0.28]
    SparkRadioButton: [0.08, 0.41]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [SparkTextLink](sparkcomponenttextlink-sparktextlink.md) |
| 0.39 | 1 | [InputGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-inputgroup-clearbutton.md) |
| 0.39 | 1 | [ProgressBarView](sparkcomponentprogressbar-progressbarview.md) |
| 0.39 | 1 | [Combobox.ClearButton](../leboncoin-spark-web/spark-ui-components-combobox-clearbutton.md) |
| 0.40 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.41 | 1 | [Avatar](sparkcomponentavatar-avatar.md) |
| 0.41 | 1 | [SparkChip](sparkcomponentchip-sparkchip.md) |
| 0.41 | 1 | [SparkRadioButton](sparkcomponentselectioncontrols-sparkradiobutton.md) |
| 0.41 | 1 | [SparkCheckbox](sparkcomponentselectioncontrols-sparkcheckbox.md) |
| 0.41 | 1 | [SparkCard](sparkcomponentcard-sparkcard.md) |
| 0.42 | 1 | [SparkToggle](sparkcomponentselectioncontrols-sparktoggle.md) |
| 0.42 | 1 | [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) |
| 0.42 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.43 | 1 | [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) |
| 0.43 | 1 | [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md) |
| 0.43 | 1 | [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) |
| 0.43 | 1 | [TextFieldConfigurationItemView](sparkdemo-textfieldconfigurationitemview.md) |
| 0.43 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.44 | 1 | [IconButton](../leboncoin-spark-web/spark-ui-components-iconbutton.md) |
| 0.44 | 1 | [Button · antd](../ant-design-ant-design/antd-button.md) |
| 0.44 | 1 | [SparkTab](sparkcomponenttab-sparktab.md) |
| 0.44 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.44 | 1 | [Input.Password](../ant-design-ant-design/antd-input-password.md) |
| 0.44 | 1 | [ButtonView](sparkcomponentbutton-buttonview.md) |
| 0.45 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.45 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.45 | 1 | [ToggleConfigurationItemView](sparkdemo-toggleconfigurationitemview.md) |
| 0.45 | 1 | [TabItemViewDeprecated](sparkcomponenttab-tabitemviewdeprecated.md) |
| 0.45 | 1 | [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) |
| 0.45 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-tabs-tabspopoverabstraction-popover.md) |
| 0.45 | 1 | [TextLinkView](sparkcomponenttextlink-textlinkview.md) |
| 0.45 | 1 | [SparkUICard](spark-sparkuicard.md) |
| 0.46 | 1 | [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) |
| 0.46 | 1 | [Textarea](../leboncoin-spark-web/spark-ui-components-textarea.md) |
| 0.46 | 1 | [TabView](sparkcomponenttab-tabview.md) |
| 0.46 | 1 | [TextFieldAddons](sparkcomponenttextinput-textfieldaddons.md) |
| 0.46 | 1 | [IconButtonView](sparkcomponentbutton-iconbuttonview.md) |
| 0.46 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.46 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.46 | 1 | [ChipView](sparkcomponentchip-chipview.md) |

## Where these numbers came from

- Source: `Modules/Components/Checkbox/Sources/Core/View/SwiftUI/CheckboxView.swift`
- Read on 2026-12-02
- Fingerprint `44bce5c48c25`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
