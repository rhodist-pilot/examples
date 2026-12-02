---
component: leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Input/View/SparkUIRatingInput.swift:SparkUIRatingInput
name: SparkUIRatingInput
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 73.84
dimensions:
  accessibility: null
  api-design: 0.9
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.7857
  i18n: 0
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.92
  token-compliance: 0.24
  versioning: 1
findings: 5
failing:
  - color-tokens
  - input-defaults
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/themes/ThemePicker.kt:FontScaleItem
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/segmentedcontrol/SegmentedControl.kt:Horizontal
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/example/ExampleItem.kt:ExampleItem
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/themes/ThemePicker.kt:ThemePicker
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/component/ComponentItem.kt:ComponentConfiguratorItem
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 8c11d8da1e9f
---

# SparkUIRatingInput

[← all components](../../README.md) · 73.8 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUIRatingInput
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkUIRatingInput"]{0.240, 0.900, 0.786, 0.920, 1.000, 1.000, 1.000, 0.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 11 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 24%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 90% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read what the component renders.** Rhodist could not work out from the source code what the component renders, usually because it is built in a way Rhodist cannot follow yet. The checks that look at what it renders are left out rather than passed. Left out: Semantic elements (Accessibility), Valid roles (Accessibility), Required annotations (Accessibility), Defined annotations (Accessibility), Annotation values (Accessibility), Exposed controls (Accessibility), Labels from the page (Accessibility), Button names (Accessibility), Link names (Accessibility), Form field names (Accessibility), Image names (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

> [!WARNING]
>
> Rhodist could not work out what this component renders. Accessibility is left out of its score rather than scored, because every accessibility check looks at what the component renders.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkUIRatingInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUIRatingInput: [0.93, 0.50] radius: 8, color: #1a7f37
    FontScaleItem: [0.82, 0.30]
    Horizontal: [0.53, 0.76]
    ExampleItem: [0.33, 0.10]
    ThemePicker: [0.32, 0.24]
    ComponentConfiguratorItem: [0.22, 0.32]
    StepLabel: [0.17, 0.57]
    ModeWatcherFull: [0.13, 0.24]
    ButtonUISpinner +2 tied: [0.08, 0.79]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [FontScaleItem](../leboncoin-spark-android/spark-catalog-fontscaleitem.md) |
| 0.21 | 1 | [Horizontal](../leboncoin-spark-android/spark-horizontal.md) |
| 0.22 | 1 | [ExampleItem](../leboncoin-spark-android/spark-catalog-exampleitem.md) |
| 0.22 | 1 | [ThemePicker](../leboncoin-spark-android/spark-catalog-themepicker.md) |
| 0.22 | 1 | [ComponentConfiguratorItem](../leboncoin-spark-android/spark-catalog-componentconfiguratoritem.md) |
| 0.22 | 1 | [StepLabel](../leboncoin-spark-android/spark-steplabel.md) |
| 0.22 | 1 | [ModeWatcherFull](../svecosystem-mode-watcher/mode-watcher-modewatcherfull.md) |
| 0.23 | 3 | [ButtonUISpinner](spark-buttonuispinner.md), [IconButtonUIView](spark-iconbuttonuiview.md), [SegmentedGaugeSegmentMarkerUIView](spark-segmentedgaugesegmentmarkeruiview.md) |
| 0.23 | 1 | [ChipDashed](../leboncoin-spark-android/spark-chipdashed.md) |
| 0.23 | 1 | [Ai](../leboncoin-spark-android/spark-ai.md) |
| 0.23 | 1 | [Vertical](../leboncoin-spark-android/spark-vertical.md) |
| 0.23 | 3 | [TagFilled](../leboncoin-spark-android/spark-tagfilled.md), [TagOutlined](../leboncoin-spark-android/spark-tagoutlined.md), [TagTinted](../leboncoin-spark-android/spark-tagtinted.md) |
| 0.24 | 1 | [NModalProvider](../tusen-ai-naive-ui/naive-ui-nmodalprovider.md) |
| 0.24 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.24 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.24 | 2 | [SegmentedGauge](../leboncoin-spark-android/spark-segmentedgauge.md), [SegmentedGaugeShort](../leboncoin-spark-android/spark-segmentedgaugeshort.md) |
| 0.24 | 2 | [IconSwitchTransition](../tusen-ai-naive-ui/naive-ui-iconswitchtransition.md), [Wrapper](../tusen-ai-naive-ui/naive-ui-wrapper.md) |
| 0.24 | 1 | [NzImageGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimagegroup.md) |
| 0.24 | 9 | [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md), [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md), [DialogViewport](../mui-base-ui/base-ui-react-dialogviewport.md), [MenuViewport](../mui-base-ui/base-ui-react-menuviewport.md), [MeterValue](../mui-base-ui/base-ui-react-metervalue.md), [PopoverViewport](../mui-base-ui/base-ui-react-popoverviewport.md) and 3 more |
| 0.24 | 1 | [Spacer](../leboncoin-spark-android/spark-core-spacer.md) |
| 0.24 | 1 | [AcmeElement](../acme-design-system/fixture-feature-lit-base-class-acmeelement.md) |
| 0.24 | 5 | [AccordionHeader](../mui-base-ui/base-ui-react-accordionheader.md), [ComboboxArrow](../mui-base-ui/base-ui-react-comboboxarrow.md), [ComboboxBackdrop](../mui-base-ui/base-ui-react-comboboxbackdrop.md), [ComboboxIcon](../mui-base-ui/base-ui-react-comboboxicon.md), [ComboboxInputGroup](../mui-base-ui/base-ui-react-comboboxinputgroup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Rating/Sources/Core/Input/View/SparkUIRatingInput.swift`
- Read on 2026-12-02
- Fingerprint `8c11d8da1e9f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
