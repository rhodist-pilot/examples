---
component: leboncoin/spark-ios#Modules/Components/FormField/Sources/Core/View/UIKit/FormFieldUIView.swift:FormFieldUIView
name: FormFieldUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 64.39
dimensions:
  accessibility: 0.5294
  api-design: 0.8
  code-quality: 0.888
  composition: 0.625
  dependencies: 1
  documentation: 0.7857
  i18n: 1
  performance: 1
  resilience: 0
  security: 1
  testing: 0.3846
  token-compliance: 0.2286
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - button-name
  - edge-case-coverage
  - image-name
  - input-defaults
  - interaction-tests
  - null-tolerance
  - small-files
  - spacing-tokens
  - style-overrides
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/UIKit/SparkUITag.swift:SparkUITag
  - leboncoin/spark-ios#Modules/Components/SegmentedGauge/Sources/Core/View/UIKit/SparkUISegmentedGauge.swift:SparkUISegmentedGauge
  - leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/UIKit/SparkUISnackbar.swift:SparkUISnackbar
  - leboncoin/spark-ios#Modules/Components/Chip/Sources/Core/View/UIKit/SparkUIChip.swift:SparkUIChip
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/UIKit/Internal/TabSegmentUIControl.swift:TabSegmentUIControl
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 15c7d0213906
---

# FormFieldUIView

[← all components](../../README.md) · 64.4 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FormFieldUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FormFieldUIView"]{0.529, 0.229, 0.800, 0.786, 0.385, 1.000, 0.888, 1.000, 1.000, 0.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 · 1 could not be checked | 53%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 23%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 5 | 38%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 89% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 7 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| File size | Code Quality | 63% | The component is small enough to read in one sitting. | The component is 523 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

12 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView          identifier="(dynamic)"  ·  accessibilityElement="false"  ·  1 styles, 1 hardcoded
├─ UIStackView  1 styles, 1 hardcoded
├─ UIStackView  1 styles, 1 hardcoded
├─ UIStackView
├─ UIButton
├─ UIStackView  1 styles, 1 hardcoded
├─ UIStackView  1 styles, 1 hardcoded
├─ UIImageView  isHidden="(dynamic)"
├─ UILabel
├─ UILabel
├─ UIStackView
└─ UILabel
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 1 hardcoded style value that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.
- (!) **UIButton** — Interactive, with no accessible name.
- (!) **UIButton** — Responds to pointer input but not to the keyboard.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.
- (!) **UIImageView** — Image with no alternative text.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title FormFieldUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FormFieldUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUITag: [0.82, 0.57]
    SparkUISegmentedGauge: [0.66, 0.89]
    SparkUISnackbar: [0.58, 0.90]
    SparkUIChip: [0.34, 0.77]
    TabSegmentUIControl: [0.25, 0.78]
    SparkUIRatingDisplay +1 tied: [0.21, 0.84]
    SparkUITextLink: [0.12, 0.79]
    SnackbarUIView: [0.08, 0.28]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.28 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.28 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.29 | 1 | [SparkUIChip](spark-sparkuichip.md) |
| 0.30 | 1 | [TabSegmentUIControl](spark-tabsegmentuicontrol.md) |
| 0.30 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.31 | 1 | [SparkUITextLink](spark-sparkuitextlink.md) |
| 0.31 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.31 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.32 | 1 | [BadgedBoxIntentPreview](../leboncoin-spark-android/spark-badgedboxintentpreview.md) |
| 0.33 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.33 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.33 | 1 | [SparkUISlider](spark-sparkuislider.md) |
| 0.33 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.33 | 1 | [MicroAnimationContentUIView](spark-microanimationcontentuiview.md) |
| 0.33 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.33 | 1 | [RatingSimpleSample](../leboncoin-spark-android/spark-catalog-ratingsimplesample.md) |
| 0.34 | 1 | [TabItemUIView](spark-tabitemuiview.md) |
| 0.34 | 1 | [ContentView](spark-contentview.md) |
| 0.34 | 1 | [CheckboxUIView](spark-checkboxuiview.md) |
| 0.34 | 1 | [DevModeView](sparkdemo-devmodeview.md) |
| 0.34 | 1 | [ContextMenuTrigger](../radix-ui-primitives/radix-ui-react-context-menu-contextmenutrigger.md) |
| 0.35 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.35 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.35 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.35 | 1 | [FilterExample](../leboncoin-spark-android/spark-catalog-filterexample.md) |
| 0.35 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.35 | 1 | [SingleRowExample](../leboncoin-spark-android/spark-catalog-singlerowexample.md) |
| 0.35 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.35 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.35 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.35 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.35 | 1 | [ZoomableImageView](spark-zoomableimageview.md) |
| 0.36 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.36 | 1 | [PriceLevelExample](../leboncoin-spark-android/spark-catalog-pricelevelexample.md) |
| 0.36 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.36 | 1 | [ColorItemView](sparkdemo-coloritemview.md) |
| 0.36 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/FormField/Sources/Core/View/UIKit/FormFieldUIView.swift`
- Read on 2026-12-02
- Fingerprint `15c7d0213906`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
