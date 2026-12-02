---
component: leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Button/ButtonUIView.swift:ButtonUIView
name: ButtonUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 69.75
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.4
  i18n: 1
  performance: 1
  resilience: null
  security: 1
  testing: 0.54
  token-compliance: 0.24
  versioning: 1
findings: 7
failing:
  - accessibility-tests
  - color-tokens
  - component-description
  - edge-case-coverage
  - style-overrides
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/Deprecated/ProgressBarMainUIViewDeprecated.swift:ProgressBarMainUIViewDeprecated
  - acme/design-system#installed-pods/Sources/Storefront/PriceTag.swift:PriceTag
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/Deprecated/SpinnerUIView.swift:SpinnerUIView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/Card/Integration/CardComponentUIView.swift:ContentView
  - leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/UIKit/SparkUIDivider.swift:SparkUIDivider
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 4bf4a7e84242
---

# ButtonUIView

[← all components](../../README.md) · 69.8 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ButtonUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ButtonUIView"]{0.240, 1.000, 0.400, 0.540, 1.000, 1.000, 1.000, 1.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 24%, below threshold |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 3 of 5 | 40%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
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

4 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ButtonMainUIView  identifier="(dynamic)"
├─ UIStackView
├─ UIView         isHidden="(dynamic)"
└─ UILabel        1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UILabel** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ButtonMainUIView](spark-buttonmainuiview.md) | — | 69.8 |

## How it compares

```mermaid
quadrantChart
    title ButtonUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ButtonUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressBarMainUIViewDeprecated: [0.82, 0.60]
    PriceTag: [0.82, 0.25]
    SpinnerUIView: [0.67, 0.45]
    ContentView: [0.65, 0.90]
    SparkUIDivider: [0.59, 0.73]
    RadioButtonToggleUIView: [0.24, 0.40]
    CheckboxControlUIView: [0.12, 0.45]
    BadgeUIView: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.19 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.19 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.19 | 1 | [ContentView](spark-contentview.md) |
| 0.20 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.22 | 1 | [RadioButtonToggleUIView](spark-radiobuttontoggleuiview.md) |
| 0.22 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.22 | 1 | [BadgeUIView](spark-badgeuiview.md) |
| 0.22 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.22 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.22 | 1 | [DividerSeparatorUIView](spark-dividerseparatoruiview.md) |
| 0.23 | 1 | [SparkUIProgressBarIndeterminate](spark-sparkuiprogressbarindeterminate.md) |
| 0.23 | 1 | [ToolbarDemo](../huntabyte-bits-ui/docs-toolbardemo.md) |
| 0.23 | 1 | [ButtonImageView](sparkcomponentbutton-buttonimageview.md) |
| 0.23 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.23 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.23 | 1 | [InputOTPSlot](sparkcomponentinputotp-inputotpslot.md) |
| 0.23 | 2 | [MeterDemoCustom](../huntabyte-bits-ui/docs-meterdemocustom.md), [ProgressDemoCustom](../huntabyte-bits-ui/docs-progressdemocustom.md) |
| 0.23 | 1 | [Toc](../huntabyte-bits-ui/docs-toc.md) |
| 0.23 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.23 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.23 | 1 | [LightSwitch](../huntabyte-bits-ui/docs-lightswitch.md) |
| 0.23 | 1 | [AvatarDemo](../huntabyte-bits-ui/docs-avatardemo.md) |
| 0.24 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.24 | 1 | [FormFieldDynamicUIView](spark-formfielddynamicuiview.md) |
| 0.24 | 2 | [SliderDemo](../huntabyte-bits-ui/docs-sliderdemo.md), [SliderDemoVertical](../huntabyte-bits-ui/docs-sliderdemovertical.md) |
| 0.24 | 1 | [SelectDemoCustomAnchor](../huntabyte-bits-ui/docs-selectdemocustomanchor.md) |
| 0.24 | 1 | [SparkUIProgressBar](spark-sparkuiprogressbar.md) |
| 0.24 | 1 | [ProgressTrackerTrackUIView](spark-progresstrackertrackuiview.md) |
| 0.24 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.24 | 1 | [A11YLabel](spark-a11ylabel.md) |
| 0.24 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.24 | 1 | [TooltipDemoDelayDuration](../huntabyte-bits-ui/docs-tooltipdemodelayduration.md) |
| 0.24 | 1 | [CssVarsDetailsMobile](../huntabyte-bits-ui/docs-cssvarsdetailsmobile.md) |
| 0.24 | 1 | [Callout](../huntabyte-bits-ui/docs-callout.md) |
| 0.24 | 1 | [ContextMenuDemoTransition](../huntabyte-bits-ui/docs-contextmenudemotransition.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Button/ButtonUIView.swift`
- Read on 2026-12-02
- Fingerprint `4bf4a7e84242`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
