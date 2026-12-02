---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingInput.kt:RatingInput
name: RatingInput
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 79
dimensions:
  accessibility: 0.5
  api-design: 0.9125
  code-quality: 0.9695
  composition: 0.75
  dependencies: 1
  documentation: 0.8125
  i18n: 0
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 9
failing:
  - composed-content
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - keyboard-operability
  - locale-aware-formatting
  - semantic-elements
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/rating/RatingConfigurator.kt:ConfiguredRating
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/buttons/ButtonsExamples.kt:ButtonToggle
  - ant-design/ant-design#components/back-top/index.tsx:BackTop
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRailItem.kt:SparkNavigationRailItem
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/segmentedcontrol/SegmentedControl.kt:SegmentWrapper
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5bce63938b33
---

# RatingInput

[← all components](../../README.md) · 79.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title RatingInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["RatingInput"]{0.500, 1.000, 0.912, 0.813, 0.892, 0.333, 0.970, 1.000, 0.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 4 · 1 could not be checked | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 91% |
| Documentation | 0.10 | 70% | 5 of 7 | 81% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 97% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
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

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Row  disabled="(dynamic)"  ·  1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Row** — Interactive, with no accessible name.
- (!) **Row** — Responds to pointer input but not to the keyboard.
- (~) **Row** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [RatingInputSample](spark-catalog-ratinginputsample.md) | 45.6 |
| [ConfiguredRating](spark-catalog-configuredrating.md) | 64.8 |

## How it compares

```mermaid
quadrantChart
    title RatingInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RatingInput: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfiguredRating: [0.82, 0.17]
    ButtonToggle: [0.37, 0.32]
    BackTop: [0.30, 0.10]
    SparkNavigationRailItem: [0.29, 0.65]
    SegmentWrapper: [0.20, 0.26]
    RatingDisplay: [0.17, 0.30]
    NavigationRailItem: [0.13, 0.71]
    NgAntdColorBlock: [0.08, 0.23]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [ConfiguredRating](spark-catalog-configuredrating.md) |
| 0.37 | 1 | [ButtonToggle](spark-catalog-buttontoggle.md) |
| 0.37 | 1 | [BackTop](../ant-design-ant-design/antd-components-back-top-index-backtop.md) |
| 0.37 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.38 | 1 | [SegmentWrapper](spark-segmentwrapper.md) |
| 0.38 | 1 | [RatingDisplay](spark-ratingdisplay.md) |
| 0.39 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.39 | 1 | [NgAntdColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorblock.md) |
| 0.39 | 1 | [Badge](../tusen-ai-naive-ui/naive-ui-badge.md) |
| 0.39 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.40 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.40 | 1 | [IconButton · spark](spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) |
| 0.40 | 2 | [Indicator · spark](spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.40 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.40 | 1 | [SparkNudger](spark-sparknudger.md) |
| 0.41 | 1 | [AnimatedCounterText](spark-animatedcountertext.md) |
| 0.41 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.41 | 1 | [PreviewFileClearButton](spark-previewfileclearbutton.md) |
| 0.41 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.41 | 1 | [DotsIndicatorDot](../leboncoin-spark-ios/sparkcomponentdotsindicator-dotsindicatordot.md) |
| 0.41 | 1 | [SingleExampleShowcase](catalog-singleexampleshowcase.md) |
| 0.41 | 1 | [Tab](spark-tab.md) |
| 0.41 | 1 | [DropdownEnum](spark-catalog-dropdownenum.md) |
| 0.41 | 1 | [RatingFull](spark-ratingfull.md) |
| 0.41 | 1 | [OnlineIndicator](spark-onlineindicator.md) |
| 0.41 | 1 | [IconButton · spark](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.41 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.42 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.42 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.42 | 1 | [Card.Grid](../ant-design-ant-design/antd-card-grid.md) |
| 0.42 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.42 | 1 | [AllComponentsShowcase](catalog-allcomponentsshowcase.md) |
| 0.42 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.42 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.42 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.42 | 1 | [NzRateItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzrateitem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingInput.kt`
- Read on 2026-12-02
- Fingerprint `5bce63938b33`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
