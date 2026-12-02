---
component: leboncoin/spark-ios#Modules/Components/Slider/Sources/Core/View/SwiftUI/SparkSlider.swift:SparkSlider
name: SparkSlider
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 70.73
dimensions:
  accessibility: 1
  api-design: 0.6631
  code-quality: 0.8586
  composition: 0.625
  dependencies: 1
  documentation: 0.7857
  i18n: null
  performance: 1
  resilience: 0.3333
  security: 1
  testing: 0.4154
  token-compliance: 0.2308
  versioning: 1
findings: 14
failing:
  - accessibility-tests
  - color-tokens
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-inputs
  - input-defaults
  - input-naming
  - interaction-tests
  - null-tolerance
  - small-files
  - spacing-tokens
  - style-overrides
  - typography-tokens
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Card/Sources/Core/Template/AwarenessCard/View/SparkAwarenessCard.swift:SparkAwarenessCard
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/SwiftUI/SparkTag.swift:SparkTag
  - leboncoin/spark-ios#Modules/Components/FormField/Sources/Core/View/SwiftUI/FormFieldView.swift:FormFieldView
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/Deprecated/TextFieldView.swift:TextFieldView
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/Addons/View/SwiftUI/Deprecated/TextFieldAddons.swift:TextFieldAddons
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: abb3b43d4005
---

# SparkSlider

[← all components](../../README.md) · 70.7 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkSlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkSlider"]{1.000, 0.231, 0.663, 0.786, 0.415, 1.000, 0.859, 1.000, 0.333, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 1 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 2 of 5 | 23%, below threshold |
| API Design | 0.10 | 70% | 2 of 6 | 66%, below threshold |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 86% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input naming | API Design | 17% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: maxValueLabel (slot), minValueLabel (slot), titleLabel (slot), value (ref), valueLabel (slot). |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| File size | Code Quality | 30% | The component is small enough to read in one sitting. | The component is 719 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 8 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input defaults | API Design | 38% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

14 elements, nested 4 deep: 0 interactive, 6 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkVStack            accessibilityElement="combine"  ·  accessibilityIdentifier="(dynamic)"  ·  2 styles
├─ SparkAdaptiveStack  when titleLabel() is not EmptyView or valueLabel() is not EmptyView  ·  1 styles
│  ├─ self             2 styles
│  ├─ Spacer
│  └─ self             when isFloatingValueLabel is false
├─ GeometryReader      when isFloatingValueLabel is true and valueLabel() is not EmptyView  ·  2 styles
│  └─ ZStack           1 styles
│     ├─ self
│     └─ self          when isFloatingValueLabel is true and valueLabel() is not EmptyView  ·  1 styles
├─ self                when isFloatingValueLabel is false or valueLabel() is EmptyView
└─ SparkHStack         when minValueLabel() is not EmptyView or maxValueLabel() is not EmptyView  ·  accessibilityElement="ignore"  ·  3 styles
   ├─ self
   ├─ Spacer
   └─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkAdaptiveStack](sparkcommon-sparkadaptivestack.md) | — | 73.3 |
| [SparkHStack](sparkcommon-sparkhstack.md) | — | 69.5 |
| [SparkVStack](sparkcommon-sparkvstack.md) | — | 69.5 |

## How it compares

```mermaid
quadrantChart
    title SparkSlider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkAwarenessCard: [0.82, 0.27]
    SparkTag: [0.59, 0.10]
    FormFieldView: [0.33, 0.51]
    TextFieldView: [0.29, 0.51]
    TextFieldAddons: [0.29, 0.39]
    SparkCircularMeter: [0.14, 0.87]
    SparkSegmentedGauge: [0.11, 0.50]
    SparkTextField: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.37 | 1 | [SparkAwarenessCard](sparkcomponentcard-sparkawarenesscard.md) |
| 0.39 | 1 | [SparkTag](sparkcomponenttag-sparktag.md) |
| 0.42 | 1 | [FormFieldView](sparkcomponentformfield-formfieldview.md) |
| 0.42 | 1 | [TextFieldView](sparkcomponenttextinput-textfieldview.md) |
| 0.42 | 1 | [TextFieldAddons](sparkcomponenttextinput-textfieldaddons.md) |
| 0.44 | 1 | [SparkCircularMeter](sparkcomponentcircularmeter-sparkcircularmeter.md) |
| 0.44 | 1 | [SparkSegmentedGauge](sparkcomponentsegmentedgauge-sparksegmentedgauge.md) |
| 0.44 | 1 | [SparkTextField](sparkcomponenttextinput-sparktextfield.md) |
| 0.45 | 1 | [SparkTab](sparkcomponenttab-sparktab.md) |
| 0.45 | 1 | [SparkStepper](sparkcomponentstepper-sparkstepper.md) |
| 0.46 | 1 | [SnackbarView](sparkcomponentsnackbar-snackbarview.md) |
| 0.47 | 1 | [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) |
| 0.47 | 1 | [RadioButtonGroupView](sparkcomponentradiobutton-radiobuttongroupview.md) |
| 0.47 | 1 | [SparkRatingDisplay](sparkcomponentrating-sparkratingdisplay.md) |
| 0.47 | 1 | [Tabs](../acme-design-system/acme-react-tabs.md) |
| 0.48 | 1 | [SparkButton](sparkcomponentbutton-sparkbutton.md) |
| 0.48 | 1 | [ProgressBarView](sparkcomponentprogressbar-progressbarview.md) |
| 0.48 | 1 | [SparkTabItemRenderer](sparkcomponenttab-sparktabitemrenderer.md) |
| 0.48 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.49 | 1 | [FloatButtonGroup](../ant-design-ant-design/antd-floatbuttongroup.md) |
| 0.49 | 1 | [SparkFileUploadDropzone](sparkcomponentfileupload-sparkfileuploaddropzone.md) |
| 0.49 | 2 | [HorizontalDivider](../leboncoin-spark-android/spark-horizontaldivider.md), [VerticalDivider](../leboncoin-spark-android/spark-verticaldivider.md) |
| 0.49 | 1 | [TabPanel](../acme-design-system/acme-react-tabpanel.md) |
| 0.49 | 1 | [Dialog](../acme-design-system/fixture-feature-react-composition-dialog.md) |
| 0.50 | 1 | [ReversibleHStack](sparkcommon-reversiblehstack.md) |
| 0.50 | 1 | [SparkCard](sparkcomponentcard-sparkcard.md) |
| 0.50 | 1 | [SparkSegmentedControl](sparkcomponentsegmentedcontrol-sparksegmentedcontrol.md) |
| 0.50 | 1 | [SparkFileUploadButton](sparkcomponentfileupload-sparkfileuploadbutton.md) |
| 0.50 | 1 | [TabList](../acme-design-system/acme-react-tablist.md) |
| 0.50 | 1 | [StepperConfigurationItemView](sparkdemo-stepperconfigurationitemview.md) |
| 0.50 | 1 | [CheckboxInput](../leboncoin-spark-web/spark-ui-components-checkboxinput.md) |
| 0.50 | 1 | [SparkDivider](sparkcomponentdivider-sparkdivider.md) |
| 0.51 | 1 | [IconView](sparkcomponenticon-iconview.md) |
| 0.51 | 1 | [CheckboxView](sparkcomponentcheckbox-checkboxview.md) |
| 0.51 | 1 | [SelectionCardContainer](../leboncoin-spark-android/spark-selectioncardcontainer.md) |
| 0.51 | 1 | [SparkAdaptiveStack](sparkcommon-sparkadaptivestack.md) |
| 0.51 | 1 | [PurePanel](../ant-design-ant-design/antd-components-notification-purepanel-purepanel.md) |
| 0.51 | 1 | [SparkBadge](sparkcomponentbadge-sparkbadge.md) |
| 0.51 | 1 | [TextLinkView](sparkcomponenttextlink-textlinkview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Slider/Sources/Core/View/SwiftUI/SparkSlider.swift`
- Read on 2026-12-02
- Fingerprint `abb3b43d4005`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
