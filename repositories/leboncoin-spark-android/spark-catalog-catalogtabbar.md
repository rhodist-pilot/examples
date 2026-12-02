---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/tabbar/CatalogTabBar.kt:CatalogTabBar
name: CatalogTabBar
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 52.69
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.375
  i18n: 0
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0
  token-compliance: 0.2629
  versioning: null
findings: 10
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - rtl-layout-awareness
  - spacing-tokens
  - test-existence
  - theme-compatibility
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/BadgedBox.kt:SparkBadgedBox
  - leboncoin/spark-android#catalog/src/main/kotlin/com/adevinta/spark/catalog/BenchmarkActivity.kt:ScenarioShowcase
  - leboncoin/spark-web#packages/components/src/carousel/CarouselSlides.tsx:Carousel.Slides
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/Tab.kt:TabLayout
  - leboncoin/spark-android#spark-core/src/commonMain/kotlin/com/adevinta/spark/tools/modifiers/UsageOverlay.kt:SlotArea
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d08d594d6ba5
---

# CatalogTabBar

[← all components](../../README.md) · 52.7 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title CatalogTabBar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["CatalogTabBar"]{0.263, 1.000, 0.375, 0.000, 0.333, 1.000, 1.000, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 26%, below threshold |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, children. |
| Right-to-left layout | Internationalization | 0% | Every directional style follows the direction of the text. | Replace the 2 physical directional propert(ies) with logical equivalents (inline-start, inline-end), which follow text direction automatically. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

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

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Row         3 styles, 3 hardcoded
└─ AppIcon
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Row** — 3 hardcoded style values that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [AppIcon](spark-catalog-appicon.md) | — | 50.9 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [HomeTabBar](spark-catalog-hometabbar.md) | 59.0 |

## How it compares

```mermaid
quadrantChart
    title CatalogTabBar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CatalogTabBar: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkBadgedBox: [0.82, 0.90]
    ScenarioShowcase: [0.67, 0.34]
    Carousel.Slides: [0.31, 0.87]
    TabLayout: [0.26, 0.80]
    SlotArea: [0.22, 0.61]
    SparkSegmentedGauge: [0.16, 0.74]
    LabelledDivider: [0.13, 0.86]
    Slider.MaxValue +1 tied: [0.08, 0.88]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.16 | 1 | [ScenarioShowcase](catalog-scenarioshowcase.md) |
| 0.19 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.19 | 1 | [TabLayout](spark-tablayout.md) |
| 0.19 | 1 | [SlotArea](spark-core-slotarea.md) |
| 0.20 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.20 | 1 | [LabelledDivider](spark-labelleddivider.md) |
| 0.20 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.21 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.21 | 1 | [ButtonGroupLayout](spark-catalog-buttongrouplayout.md) |
| 0.21 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.21 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.21 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.21 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.21 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.22 | 2 | [AnimatedButtons](../leboncoin-spark-web/spark-animatedbuttons.md), [Carousel.Viewport](../leboncoin-spark-web/spark-ui-components-carousel-viewport.md) |
| 0.22 | 1 | [CheckboxCardStates](spark-checkboxcardstates.md) |
| 0.22 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.22 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.22 | 1 | [NavigationBarItemLayout](spark-catalog-navigationbaritemlayout.md) |
| 0.22 | 4 | [SparkHStack](../leboncoin-spark-ios/sparkcommon-sparkhstack.md), [SparkLazyHStack](../leboncoin-spark-ios/sparkcommon-sparklazyhstack.md), [SparkLazyVStack](../leboncoin-spark-ios/sparkcommon-sparklazyvstack.md), [SparkVStack](../leboncoin-spark-ios/sparkcommon-sparkvstack.md) |
| 0.22 | 1 | [Avatar.Placeholder](../leboncoin-spark-web/spark-ui-components-avatar-placeholder.md) |
| 0.22 | 1 | [FileUploadPreviewGroupComponentView](../leboncoin-spark-ios/sparkdemo-fileuploadpreviewgroupcomponentview.md) |
| 0.22 | 2 | [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md), [LabeledRadioButtonGroupExample](spark-catalog-labeledradiobuttongroupexample.md) |
| 0.22 | 1 | [RatingInputSample](spark-catalog-ratinginputsample.md) |
| 0.22 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.22 | 1 | [FormFieldDynamicUIView](../leboncoin-spark-ios/spark-formfielddynamicuiview.md) |
| 0.22 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.22 | 2 | [ButtonSample](spark-buttonsample.md), [RatingsScenario](spark-catalog-ratingsscenario.md) |
| 0.22 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/tabbar/CatalogTabBar.kt`
- Read on 2026-12-02
- Fingerprint `d08d594d6ba5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
