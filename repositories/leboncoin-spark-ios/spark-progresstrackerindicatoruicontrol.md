---
component: leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerIndicatorUIControl.swift:ProgressTrackerIndicatorUIControl
name: ProgressTrackerIndicatorUIControl
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 65.74
dimensions:
  accessibility: 0.5294
  api-design: 1
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.4
  i18n: 1
  performance: 1
  resilience: null
  security: 1
  testing: 0.4154
  token-compliance: 0.1169
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - border-tokens
  - button-name
  - color-tokens
  - component-description
  - edge-case-coverage
  - image-name
  - interaction-tests
  - style-overrides
  - theme-compatibility
  - typography-tokens
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Slider/Sources/Core/Deprecated/Handle/View/SliderHandleUIControlDeprecated.swift:SliderHandleUIControlDeprecated
  - leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Main/ButtonMainUIView.swift:ButtonMainUIView
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/UIKit/Internal/TabSegmentUIControl.swift:TabSegmentUIControl
  - leboncoin/spark-ios#Modules/Components/Checkbox/Sources/Core/View/UIKit/CheckboxUIView.swift:CheckboxUIView
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/Deprecated/TextLinkUIView.swift:TextLinkUIView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 334507faf353
---

# ProgressTrackerIndicatorUIControl

[← all components](../../README.md) · 65.7 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ProgressTrackerIndicatorUIControl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ProgressTrackerIndicatorUIControl"]{0.529, 0.117, 1.000, 0.400, 0.415, 1.000, 1.000, 1.000, 1.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 · 1 could not be checked | 53%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 5 | 12%, below threshold |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 3 of 5 | 40%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIControl       3 styles, 3 hardcoded
├─ UIView       1 styles, 1 hardcoded
├─ UILabel      2 styles, 2 hardcoded
└─ UIImageView  1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **UIControl** — Interactive, with no accessible name.
- (!) **UIControl** — Responds to pointer input but not to the keyboard.
- (~) **UIControl** — 3 hardcoded style values that could come from design tokens.
- (~) **UIView** — 1 hardcoded style value that could come from design tokens.
- (~) **UILabel** — 2 hardcoded style values that could come from design tokens.
- (~) **UIImageView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ProgressTrackerIndicatorUIControl
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ProgressTrackerIndicatorUIControl: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderHandleUIControlDeprecated: [0.82, 0.52]
    ButtonMainUIView: [0.52, 0.63]
    TabSegmentUIControl: [0.41, 0.78]
    CheckboxUIView: [0.38, 0.55]
    TextLinkUIView: [0.37, 0.73]
    SparkUICheckbox: [0.35, 0.82]
    SparkUISwitch: [0.17, 0.72]
    SparkUIRadioButton: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [SliderHandleUIControlDeprecated](spark-sliderhandleuicontroldeprecated.md) |
| 0.26 | 1 | [ButtonMainUIView](spark-buttonmainuiview.md) |
| 0.27 | 1 | [TabSegmentUIControl](spark-tabsegmentuicontrol.md) |
| 0.27 | 1 | [CheckboxUIView](spark-checkboxuiview.md) |
| 0.27 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.27 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.28 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.28 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.29 | 1 | [TabItemUIView](spark-tabitemuiview.md) |
| 0.30 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.30 | 1 | [Button · @fixture/feature-react-composition](../acme-design-system/fixture-feature-react-composition-button.md) |
| 0.30 | 1 | [BadgeUIView](spark-badgeuiview.md) |
| 0.31 | 1 | [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) |
| 0.31 | 1 | [ChipUIView](spark-chipuiview.md) |
| 0.31 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.31 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.31 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.31 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.32 | 1 | [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) |
| 0.32 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.32 | 1 | [ClearButton](sparkcomponentformfield-clearbutton.md) |
| 0.33 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.34 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.34 | 1 | [CheckboxGroupUIView](spark-checkboxgroupuiview.md) |
| 0.34 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.34 | 1 | [SparkUIChip](spark-sparkuichip.md) |
| 0.34 | 1 | [Callout](../acme-design-system/fixture-feature-vue-scss-callout.md) |
| 0.34 | 1 | [TextFieldClearButton](sparkcomponenttextinput-textfieldclearbutton.md) |
| 0.34 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.34 | 1 | [TabItemViewDeprecated](sparkcomponenttab-tabitemviewdeprecated.md) |
| 0.34 | 1 | [TabUIView](spark-tabuiview.md) |
| 0.34 | 1 | [TypographyItemView](sparkdemo-typographyitemview.md) |
| 0.35 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.35 | 1 | [MicroAnimationContentUIView](spark-microanimationcontentuiview.md) |
| 0.35 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.35 | 1 | [DimItemView](sparkdemo-dimitemview.md) |
| 0.35 | 1 | [BorderItemView](sparkdemo-borderitemview.md) |
| 0.35 | 1 | [LayoutSpacingItemView](sparkdemo-layoutspacingitemview.md) |
| 0.35 | 1 | [ProgressTrackerIndicatorView](sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.35 | 1 | [CompanyAvatarPlaceholder](../leboncoin-spark-android/spark-companyavatarplaceholder.md) |

## Where these numbers came from

- Source: `Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerIndicatorUIControl.swift`
- Read on 2026-12-02
- Fingerprint `334507faf353`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
