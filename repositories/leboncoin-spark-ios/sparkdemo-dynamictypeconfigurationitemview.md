---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/DynamicTypeConfigurationItemView.swift:DynamicTypeConfigurationItemView
name: DynamicTypeConfigurationItemView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 72.88
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2857
  i18n: 0
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.92
  token-compliance: 0.6594
  versioning: 1
findings: 12
failing:
  - component-description
  - composed-content
  - empty-state-handling
  - error-containment
  - input-documentation
  - input-naming
  - pluralization
  - style-overrides
  - text-overflow-handling
  - translatable-text
  - typography-tokens
  - usage-examples
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/CheckboxExamples.kt:LabeledCheckboxGroupHorizontalExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/RadioButtonExamples.kt:LabeledRadioButtonGroupHorizontalExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/bottomsheet/BottomSheetConfigurator.kt:TextContent
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/bottomsheet/BottomSheetExamples.kt:TextContent
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ThemeConfigurationItemView.swift:ThemeConfigurationItemView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 5913d4ee667f
---

# DynamicTypeConfigurationItemView

[← all components](../../README.md) · 72.9 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DynamicTypeConfigurationItemView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["DynamicTypeConfigurationItemView"]{0.659, 0.833, 0.286, 0.920, 1.000, 1.000, 1.000, 0.000, 0.500, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 4 of 5 | 66% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 3 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: selectedValue, values. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: selectedValue (ref). |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
VStack                             1 styles
├─ Text                            text from computed  ·  1 styles, 1 hardcoded
└─ HStack                          1 styles
   ├─ Text                         "A"
   ├─ SliderConfigurationItemView
   └─ Text                         "A"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Text** — 1 hardcoded style value that could come from design tokens.
- (i) **Text** — Text written directly into the component, not through translation.
- (i) **Text** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SliderConfigurationItemView](sparkdemo-sliderconfigurationitemview.md) | — | 73.7 |

## How it compares

```mermaid
quadrantChart
    title DynamicTypeConfigurationItemView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DynamicTypeConfigurationItemView: [0.93, 0.50] radius: 8, color: #1a7f37
    LabeledCheckboxGroupHorizontalExample +1 tied: [0.82, 0.34]
    TextContent · spark-catalog: [0.43, 0.15]
    TextContent · spark-catalog: [0.41, 0.16]
    ThemeConfigurationItemView: [0.20, 0.54]
    ColorItemView: [0.17, 0.50]
    BenchmarkExampleItem: [0.09, 0.24]
    MultiRowExample: [0.08, 0.10]
    FilterExample: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 2 | [LabeledCheckboxGroupHorizontalExample](../leboncoin-spark-android/spark-catalog-labeledcheckboxgrouphorizontalexample.md), [LabeledRadioButtonGroupHorizontalExample](../leboncoin-spark-android/spark-catalog-labeledradiobuttongrouphorizontalexample.md) |
| 0.29 | 1 | [TextContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-textcontent.md) |
| 0.29 | 1 | [TextContent · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-textcontent.md) |
| 0.30 | 1 | [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) |
| 0.31 | 1 | [ColorItemView](sparkdemo-coloritemview.md) |
| 0.31 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.31 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.31 | 1 | [FilterExample](../leboncoin-spark-android/spark-catalog-filterexample.md) |
| 0.31 | 1 | [SingleRowExample](../leboncoin-spark-android/spark-catalog-singlerowexample.md) |
| 0.31 | 1 | [DevModeView](sparkdemo-devmodeview.md) |
| 0.31 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.31 | 1 | [CalendarDemoPresets](../huntabyte-bits-ui/docs-calendardemopresets.md) |
| 0.31 | 1 | [PriceLevelExample](../leboncoin-spark-android/spark-catalog-pricelevelexample.md) |
| 0.32 | 1 | [LabeledRadioButtonVerticalGroupExample](../leboncoin-spark-android/spark-catalog-labeledradiobuttonverticalgroupexample.md) |
| 0.32 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.32 | 1 | [RatingSimpleSample](../leboncoin-spark-android/spark-catalog-ratingsimplesample.md) |
| 0.32 | 1 | [LabeledCheckboxGroupVerticalExample](../leboncoin-spark-android/spark-catalog-labeledcheckboxgroupverticalexample.md) |
| 0.32 | 2 | [CustomColorsExample](../leboncoin-spark-android/spark-catalog-customcolorsexample.md), [ThreeSegmentTypesExample](../leboncoin-spark-android/spark-catalog-threesegmenttypesexample.md) |
| 0.32 | 2 | [ProgressTrackerHorizontalView](sparkcomponentprogresstracker-progresstrackerhorizontalview.md), [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md) |
| 0.32 | 1 | [Item](../leboncoin-spark-android/spark-core-item.md) |
| 0.33 | 3 | [PulseColorsExample](../leboncoin-spark-android/spark-catalog-pulsecolorsexample.md), [PulseShapesExample](../leboncoin-spark-android/spark-catalog-pulseshapesexample.md), [PulseTimingExample](../leboncoin-spark-android/spark-catalog-pulsetimingexample.md) |
| 0.33 | 1 | [WipIllustration](../leboncoin-spark-android/spark-catalog-wipillustration.md) |
| 0.33 | 1 | [ShakePresetsExample](../leboncoin-spark-android/spark-catalog-shakepresetsexample.md) |
| 0.33 | 1 | [OptionalEnumConfigurationItemView](sparkdemo-optionalenumconfigurationitemview.md) |
| 0.33 | 1 | [EnumConfigurationItemView](sparkdemo-enumconfigurationitemview.md) |
| 0.33 | 1 | [ContentTypesExample](../leboncoin-spark-android/spark-catalog-contenttypesexample.md) |
| 0.33 | 1 | [BasicPulseExample](../leboncoin-spark-android/spark-catalog-basicpulseexample.md) |
| 0.33 | 1 | [SizesExample](../leboncoin-spark-android/spark-catalog-sizesexample.md) |
| 0.33 | 1 | [HomeSlider](../huntabyte-bits-ui/docs-homeslider.md) |
| 0.33 | 1 | [SegmentedGauge.Track](../leboncoin-spark-web/spark-ui-components-segmentedgauge-track.md) |
| 0.33 | 2 | [Chip.Content](../leboncoin-spark-web/spark-ui-components-chip-content.md), [ChipIcon](../leboncoin-spark-web/spark-ui-components-chipicon.md) |
| 0.33 | 1 | [ThemeSwitcher](../huntabyte-bits-ui/docs-themeswitcher.md) |
| 0.33 | 1 | [SidebarNavMainItems](../huntabyte-bits-ui/docs-sidebarnavmainitems.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/DynamicTypeConfigurationItemView.swift`
- Read on 2026-12-02
- Fingerprint `5913d4ee667f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
