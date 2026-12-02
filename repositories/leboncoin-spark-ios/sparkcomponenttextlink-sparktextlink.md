---
component: leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/SparkTextLink.swift:SparkTextLink
name: SparkTextLink
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 85.05
dimensions:
  accessibility: 1
  api-design: 0.6429
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.7857
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.3846
  token-compliance: 1
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - input-naming
  - interaction-tests
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Chip/Sources/Core/View/SwiftUI/SparkChip.swift:SparkChip
  - leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/Deprecated/SwiftUI/Public/Button/ButtonView.swift:ButtonView
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/Deprecated/TextLinkView.swift:TextLinkView
  - leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/Deprecated/SwiftUI/Public/Icon/IconButtonView.swift:IconButtonView
  - leboncoin/spark-ios#Modules/Components/Avatar/Sources/Core/View/Internal/Avatar.swift:Avatar
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 79c38ab52fc1
---

# SparkTextLink

[← all components](../../README.md) · 85.0 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkTextLink
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkTextLink"]{1.000, 1.000, 0.643, 0.786, 0.385, 1.000, 1.000, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 64%, below threshold |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 5 | 38%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: action (event), image (slot). |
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
Button   accessibilityIdentifier="(dynamic)"  ·  trait.isLink="true"  ·  trait.isButton="false"
└─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkTextLink
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkTextLink: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkChip: [0.82, 0.37]
    ButtonView: [0.39, 0.10]
    TextLinkView: [0.27, 0.28]
    IconButtonView: [0.26, 0.10]
    Avatar: [0.24, 0.31]
    CheckboxView: [0.18, 0.44]
    Carousel.PageIndicator: [0.18, 0.48]
    SparkCard: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [SparkChip](sparkcomponentchip-sparkchip.md) |
| 0.31 | 1 | [ButtonView](sparkcomponentbutton-buttonview.md) |
| 0.32 | 1 | [TextLinkView](sparkcomponenttextlink-textlinkview.md) |
| 0.33 | 1 | [IconButtonView](sparkcomponentbutton-iconbuttonview.md) |
| 0.33 | 1 | [Avatar](sparkcomponentavatar-avatar.md) |
| 0.34 | 1 | [CheckboxView](sparkcomponentcheckbox-checkboxview.md) |
| 0.34 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.35 | 1 | [SparkCard](sparkcomponentcard-sparkcard.md) |
| 0.37 | 1 | [ChipView](sparkcomponentchip-chipview.md) |
| 0.37 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.37 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.37 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.38 | 1 | [Input.Password](../ant-design-ant-design/antd-input-password.md) |
| 0.38 | 1 | [TextFieldClearButton](sparkcomponenttextinput-textfieldclearbutton.md) |
| 0.39 | 1 | [IconButton](../acme-design-system/acme-react-iconbutton.md) |
| 0.39 | 1 | [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) |
| 0.39 | 1 | [SparkDivider](sparkcomponentdivider-sparkdivider.md) |
| 0.39 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.40 | 1 | [SnackbarView](sparkcomponentsnackbar-snackbarview.md) |
| 0.40 | 1 | [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) |
| 0.40 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.40 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.40 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.40 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.40 | 1 | [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) |
| 0.41 | 1 | [DividerView](sparkcomponentdivider-dividerview.md) |
| 0.41 | 1 | [ClearButton](sparkcomponentformfield-clearbutton.md) |
| 0.41 | 2 | [ConfigurationItemView](sparkdemo-configurationitemview.md), [ItemConfigurationView](sparkdemo-itemconfigurationview.md) |
| 0.41 | 1 | [SparkCompanyAvatar](sparkcomponentavatar-sparkcompanyavatar.md) |
| 0.41 | 1 | [Toggle](../radix-ui-primitives/radix-ui-react-toggle-toggle.md) |
| 0.41 | 1 | [MenuTrigger](../acme-design-system/fixture-feature-barrel-compound-menutrigger.md) |
| 0.41 | 1 | [InputGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-inputgroup-clearbutton.md) |
| 0.41 | 1 | [NzTextCopy](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) |
| 0.41 | 1 | [Combobox.ClearButton](../leboncoin-spark-web/spark-ui-components-combobox-clearbutton.md) |
| 0.42 | 1 | [ColorClear](../ant-design-ant-design/antd-colorclear.md) |
| 0.42 | 2 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md), [NormalOkBtn](../ant-design-ant-design/antd-normalokbtn.md) |
| 0.42 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.42 | 1 | [ColorAlphaInput](../ant-design-ant-design/antd-coloralphainput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/TextLink/Sources/Core/View/SparkTextLink.swift`
- Read on 2026-12-02
- Fingerprint `79c38ab52fc1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
