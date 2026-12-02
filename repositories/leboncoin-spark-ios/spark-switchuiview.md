---
component: leboncoin/spark-ios#Modules/Components/Switch/Sources/Core/View/UIKit/SwitchUIView.swift:SwitchUIView
name: SwitchUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 55.87
dimensions:
  accessibility: 0.2308
  api-design: 0.8
  code-quality: 0.6342
  composition: 0.625
  dependencies: 1
  documentation: 0.5714
  i18n: 1
  performance: 1
  resilience: 0
  security: 1
  testing: 0.3846
  token-compliance: 0.24
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - color-tokens
  - component-description
  - edge-case-coverage
  - image-name
  - input-defaults
  - interaction-tests
  - keyboard-operability
  - null-tolerance
  - semantic-elements
  - simple-functions
  - small-files
  - style-overrides
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/Card/Integration/CardComponentUIView.swift:ContentView
  - leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/UIKit/SparkUIDivider.swift:SparkUIDivider
  - leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Button/ButtonUIView.swift:ButtonUIView
  - leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/UIKit/SparkUISnackbar.swift:SparkUISnackbar
  - acme/design-system#installed-pods/Sources/Storefront/PriceTag.swift:PriceTag
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: bf7e7e48b828
---

# SwitchUIView

[← all components](../../README.md) · 55.9 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SwitchUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SwitchUIView"]{0.231, 0.240, 0.800, 0.571, 0.385, 1.000, 0.634, 1.000, 1.000, 0.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 4 · 1 could not be checked | 23%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 24%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 38%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 4 of 6 · 2 could not be checked | 63%, below threshold |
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
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 41 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| File size | Code Quality | 41% | The component is small enough to read in one sitting. | The component is 657 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

11 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView          1 styles, 1 hardcoded
├─ UIStackView
├─ UIView
├─ UILabel
├─ UIView       value="(dynamic)"
├─ UIStackView
├─ UIView
├─ UIView
├─ UIImageView
├─ UIView
└─ UILabel
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 1 hardcoded style value that could come from design tokens.
- (!) **UIView** — Interactive, with no accessible name.
- (!) **UIView** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SwitchUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SwitchUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    ContentView: [0.82, 0.90]
    SparkUIDivider: [0.64, 0.80]
    ButtonUIView: [0.53, 0.66]
    SparkUISnackbar: [0.42, 0.77]
    PriceTag: [0.22, 0.52]
    IconUIView: [0.22, 0.50]
    RadioButtonToggleUIView: [0.11, 0.60]
    ProgressBarMainUIViewDeprecated: [0.08, 0.72]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [ContentView](spark-contentview.md) |
| 0.23 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.23 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.24 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.25 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.25 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.25 | 1 | [RadioButtonToggleUIView](spark-radiobuttontoggleuiview.md) |
| 0.25 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.25 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.26 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.26 | 1 | [ButtonUIImageView](spark-buttonuiimageview.md) |
| 0.26 | 1 | [InputOTPSlot](sparkcomponentinputotp-inputotpslot.md) |
| 0.27 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.27 | 2 | [SliderDemo](../huntabyte-bits-ui/docs-sliderdemo.md), [SliderDemoVertical](../huntabyte-bits-ui/docs-sliderdemovertical.md) |
| 0.27 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.27 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.27 | 1 | [TypographyItemView](sparkdemo-typographyitemview.md) |
| 0.27 | 1 | [MeterDemo](../huntabyte-bits-ui/docs-meterdemo.md) |
| 0.27 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.28 | 1 | [BadgeUIView](spark-badgeuiview.md) |
| 0.28 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.28 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |
| 0.28 | 1 | [FormFieldDynamicUIView](spark-formfielddynamicuiview.md) |
| 0.28 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.28 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.28 | 1 | [ProgressTrackerTrackUIView](spark-progresstrackertrackuiview.md) |
| 0.28 | 1 | [RatingSimpleSample](../leboncoin-spark-android/spark-catalog-ratingsimplesample.md) |
| 0.28 | 1 | [ProgressDemo](../huntabyte-bits-ui/docs-progressdemo.md) |
| 0.28 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.28 | 1 | [MicroAnimationContentUIView](spark-microanimationcontentuiview.md) |
| 0.29 | 1 | [DividerSeparatorUIView](spark-dividerseparatoruiview.md) |
| 0.29 | 1 | [PopoverHideWhenDetachedTest](../sveltejs-kit/tests-popoverhidewhendetachedtest.md) |
| 0.29 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.29 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.29 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.29 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.29 | 1 | [BorderItemView](sparkdemo-borderitemview.md) |
| 0.29 | 1 | [DevModeView](sparkdemo-devmodeview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Switch/Sources/Core/View/UIKit/SwitchUIView.swift`
- Read on 2026-12-02
- Fingerprint `bf7e7e48b828`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
