---
component: leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/Deprecated/SpinnerUIView.swift:SpinnerUIView
name: SpinnerUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 67.07
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.7
  i18n: 0
  performance: 1
  resilience: null
  security: 1
  testing: 0.44
  token-compliance: 0.24
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - color-tokens
  - edge-case-coverage
  - style-overrides
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
  - visual-regression-baseline
similar:
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/Deprecated/ProgressBarMainUIViewDeprecated.swift:ProgressBarMainUIViewDeprecated
  - leboncoin/spark-ios#Modules/Components/RadioButton/Sources/Core/View/UIKit/RadioButtonToggleUIView.swift:RadioButtonToggleUIView
  - leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/UIKit/Subview/DividerSeparatorUIView.swift:DividerSeparatorUIView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/FormField/Integration/FormFieldComponentUIView.swift:FormFieldDynamicUIView
  - leboncoin/spark-ios#Modules/Components/Checkbox/Sources/Core/View/UIKit/CheckboxControlUIView.swift:CheckboxControlUIView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 19e7a52b7878
---

# SpinnerUIView

[← all components](../../README.md) · 67.1 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SpinnerUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SpinnerUIView"]{0.240, 1.000, 0.700, 0.440, 1.000, 1.000, 1.000, 0.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 24%, below threshold |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 4 of 5 | 70% |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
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
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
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

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView  identifier="(dynamic)"  ·  1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SpinnerUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SpinnerUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressBarMainUIViewDeprecated: [0.82, 0.67]
    RadioButtonToggleUIView: [0.40, 0.44]
    DividerSeparatorUIView: [0.29, 0.77]
    FormFieldDynamicUIView: [0.27, 0.90]
    CheckboxControlUIView: [0.27, 0.51]
    ProgressTrackerTrackUIView: [0.25, 0.45]
    IconUIView: [0.23, 0.25]
    RatingStarUIView: [0.08, 0.70]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.06 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.11 | 1 | [RadioButtonToggleUIView](spark-radiobuttontoggleuiview.md) |
| 0.13 | 1 | [DividerSeparatorUIView](spark-dividerseparatoruiview.md) |
| 0.13 | 1 | [FormFieldDynamicUIView](spark-formfielddynamicuiview.md) |
| 0.13 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.13 | 1 | [ProgressTrackerTrackUIView](spark-progresstrackertrackuiview.md) |
| 0.14 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.16 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.16 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.16 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.16 | 1 | [ButtonUIImageView](spark-buttonuiimageview.md) |
| 0.16 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.17 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.17 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.17 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.17 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.17 | 3 | [BorderIllustrationView](sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](sparkdemo-cornerradiusillustrationview.md) |
| 0.18 | 1 | [LabeledSwitchGroupExample](../leboncoin-spark-android/spark-catalog-labeledswitchgroupexample.md) |
| 0.18 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.18 | 1 | [ColorItemShape](sparkdemo-coloritemshape.md) |
| 0.18 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.18 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.18 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.18 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.18 | 2 | [FileUpload.Context](../leboncoin-spark-web/spark-ui-components-fileupload-context.md), [FormField.Control](../leboncoin-spark-web/spark-ui-components-formfield-control.md) |
| 0.19 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.19 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.19 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.19 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.19 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.19 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.19 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Spinner/Sources/Core/View/Deprecated/SpinnerUIView.swift`
- Read on 2026-12-02
- Fingerprint `19e7a52b7878`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
