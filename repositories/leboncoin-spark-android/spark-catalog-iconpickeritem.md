---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/icons/IconPickerItem.kt:IconPickerItem
name: IconPickerItem
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 63.89
dimensions:
  accessibility: 0.7692
  api-design: 0.9286
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: 0.4444
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 0.7702
  versioning: null
findings: 14
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - rtl-layout-awareness
  - semantic-elements
  - spacing-tokens
  - state-coverage
  - test-existence
  - text-overflow-handling
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/ColorSelector.kt:ColorSelector
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/component/Component.kt:EmptyExamplesState
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/WipIllustration.kt:WipIllustration
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarUser.kt:AvatarLetterState
  - leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/Deprecated/UIKit/SnackbarUIView.swift:SnackbarUIView
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 02eefce5973e
---

# IconPickerItem

[← all components](../../README.md) · 63.9 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title IconPickerItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["IconPickerItem"]{0.769, 0.770, 0.929, 0.071, 0.000, 0.333, 1.000, 1.000, 0.444, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 · 1 could not be checked | 77%, below threshold |
| Design Token Compliance | 0.12 | 60% | 6 of 7 | 77% |
| API Design | 0.10 | 70% | 5 of 6 | 93% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 3 | 44%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: label, selectedIcon, onIconSelected, modifier. |
| Right-to-left layout | Internationalization | 0% | Every directional style follows the direction of the text. | Replace the 2 physical directional propert(ies) with logical equivalents (inline-start, inline-end), which follow text direction automatically. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 4 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Surface           clickable  ·  3 styles
└─ Row            5 styles, 4 hardcoded
   ├─ Text        text from prop  ·  1 styles
   └─ Row         2 styles, 1 hardcoded
      ├─ Icon     when selectedIcon is provided  ·  1 styles, 1 hardcoded
      ├─ Text     text from i18n  ·  when selectedIcon is not provided  ·  2 styles
      └─ Icon     2 styles, 1 hardcoded
IconPickerDialog
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Surface** — Interactive, with no accessible name.
- (~) **Row** — 4 hardcoded style values that could come from design tokens.
- (~) **Row** — 1 hardcoded style value that could come from design tokens.
- (~) **Icon** — 1 hardcoded style value that could come from design tokens.
- (~) **Icon** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [IconPickerDialog](spark-catalog-iconpickerdialog.md) | — | 54.7 |

## How it compares

```mermaid
quadrantChart
    title IconPickerItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    IconPickerItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorSelector: [0.82, 0.36]
    EmptyExamplesState: [0.35, 0.53]
    WipIllustration: [0.20, 0.42]
    AvatarLetterState: [0.15, 0.84]
    SnackbarUIView: [0.14, 0.28]
    PromoBanner: [0.13, 0.32]
    ShakeRetriggerExample: [0.12, 0.14]
    CustomColorItem: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [ColorSelector](spark-catalog-colorselector.md) |
| 0.33 | 1 | [EmptyExamplesState](spark-catalog-emptyexamplesstate.md) |
| 0.35 | 1 | [WipIllustration](spark-catalog-wipillustration.md) |
| 0.36 | 1 | [AvatarLetterState](spark-avatarletterstate.md) |
| 0.36 | 1 | [SnackbarUIView](../leboncoin-spark-ios/spark-snackbaruiview.md) |
| 0.36 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.36 | 1 | [ShakeRetriggerExample](spark-catalog-shakeretriggerexample.md) |
| 0.36 | 1 | [CustomColorItem](spark-catalog-customcoloritem.md) |
| 0.37 | 1 | [BenchmarkExampleItem](catalog-benchmarkexampleitem.md) |
| 0.37 | 1 | [ColorTokenItem](spark-catalog-colortokenitem.md) |
| 0.37 | 1 | [LabeledCheckboxGroupVerticalExample](spark-catalog-labeledcheckboxgroupverticalexample.md) |
| 0.37 | 1 | [BadgedBoxIntentPreview](spark-badgedboxintentpreview.md) |
| 0.37 | 1 | [ColorItemView](../leboncoin-spark-ios/sparkdemo-coloritemview.md) |
| 0.37 | 1 | [LayoutSpacingItemView](../leboncoin-spark-ios/sparkdemo-layoutspacingitemview.md) |
| 0.37 | 1 | [DimItemView](../leboncoin-spark-ios/sparkdemo-dimitemview.md) |
| 0.37 | 1 | [BorderItemView](../leboncoin-spark-ios/sparkdemo-borderitemview.md) |
| 0.37 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.38 | 1 | [CounterFormattedExample](spark-catalog-counterformattedexample.md) |
| 0.38 | 1 | [CounterComponentsExample](spark-catalog-countercomponentsexample.md) |
| 0.38 | 2 | [CardContent · spark-catalog](spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.38 | 1 | [PreviewFileTexts](spark-previewfiletexts.md) |
| 0.38 | 1 | [IconButton · spark](spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) |
| 0.38 | 1 | [DropShadowItemView](../leboncoin-spark-ios/sparkdemo-dropshadowitemview.md) |
| 0.38 | 1 | [ProgressTrackerIndicatorView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.38 | 2 | [ShapeItem · spark-catalog](spark-catalog-shapeitem.md), [ShapeItem · spark-core](spark-core-shapeitem.md) |
| 0.39 | 1 | [StepperFormScaffold](spark-stepperformscaffold.md) |
| 0.39 | 1 | [CounterBasicExample](spark-catalog-counterbasicexample.md) |
| 0.39 | 1 | [SparkUITag](../leboncoin-spark-ios/spark-sparkuitag.md) |
| 0.39 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.39 | 1 | [CircularSmall](spark-circularsmall.md) |
| 0.39 | 1 | [ButtonGroupLayout](spark-catalog-buttongrouplayout.md) |
| 0.39 | 1 | [ShakeErrorExample](spark-catalog-shakeerrorexample.md) |
| 0.39 | 1 | [SparkRating](spark-sparkrating.md) |
| 0.39 | 1 | [ShakePresetsExample](spark-catalog-shakepresetsexample.md) |
| 0.39 | 3 | [PulseColorsExample](spark-catalog-pulsecolorsexample.md), [PulseShapesExample](spark-catalog-pulseshapesexample.md), [PulseTimingExample](spark-catalog-pulsetimingexample.md) |
| 0.39 | 1 | [RadioButtonContentSideExample](spark-catalog-radiobuttoncontentsideexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/icons/IconPickerItem.kt`
- Read on 2026-12-02
- Fingerprint `02eefce5973e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
