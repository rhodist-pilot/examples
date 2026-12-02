---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/snackbars/Snackbar.kt:SparkSnackbar
name: SparkSnackbar
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 81.81
dimensions:
  accessibility: 1
  api-design: 0.7738
  code-quality: 0.8333
  composition: 1
  dependencies: 1
  documentation: 0.5
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.6923
  versioning: null
findings: 10
failing:
  - color-tokens
  - component-description
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - small-files
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/snackbars/Snackbar.kt:Snackbar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/snackbars/Snackbar.kt:SnackBarContent
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:SparkCard
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt:SparkChip
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/Badge.kt:SparkBadge
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b7efe83d3e07
---

# SparkSnackbar

[← all components](../../README.md) · 81.8 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkSnackbar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkSnackbar"]{1.000, 0.692, 0.774, 0.500, 0.892, 0.333, 0.833, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 5 of 6 | 69% |
| API Design | 0.10 | 70% | 3 of 6 | 77% |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 83% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: intent, modifier, title, icon, actionLabel, onActionClick, onDismissClick, content. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 914 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 25% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input naming | API Design | 67% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |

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

5 elements, nested 3 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Surface                5 styles
├─ Column              when onActionClick != null
│  ├─ SnackBarContent  1 styles
│  └─ SnackbarAction   clickable  ·  1 styles
└─ SnackBarContent     otherwise  ·  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **SnackbarAction** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SnackbarAction](spark-snackbaraction.md) | — | 76.8 |
| [SnackBarContent](spark-snackbarcontent.md) | — | 77.1 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Snackbar](spark-snackbar.md) | 89.2 |

## How it compares

```mermaid
quadrantChart
    title SparkSnackbar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkSnackbar: [0.93, 0.50] radius: 8, color: #1a7f37
    Snackbar: [0.82, 0.65]
    SnackBarContent: [0.58, 0.40]
    SparkCard: [0.29, 0.19]
    SparkChip: [0.16, 0.51]
    SparkBadge: [0.13, 0.32]
    ExtendedFloatingActionButton: [0.12, 0.43]
    BaseSparkTag: [0.08, 0.26]
    SparkNavigationBar: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [Snackbar](spark-snackbar.md) |
| 0.36 | 1 | [SnackBarContent](spark-snackbarcontent.md) |
| 0.39 | 1 | [SparkCard](spark-sparkcard.md) |
| 0.41 | 1 | [SparkChip](spark-sparkchip.md) |
| 0.41 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.41 | 1 | [ExtendedFloatingActionButton](spark-extendedfloatingactionbutton.md) |
| 0.42 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.42 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.42 | 1 | [StepperFormScaffold](spark-stepperformscaffold.md) |
| 0.42 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.43 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |
| 0.43 | 1 | [LargeFloatingActionButton](spark-largefloatingactionbutton.md) |
| 0.43 | 1 | [IconButton · spark](spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) |
| 0.43 | 2 | [FloatingActionButton](spark-floatingactionbutton.md), [SmallFloatingActionButton](spark-smallfloatingactionbutton.md) |
| 0.43 | 1 | [SnackbarAction](spark-snackbaraction.md) |
| 0.43 | 1 | [SparkToggleLabelledContainer](spark-sparktogglelabelledcontainer.md) |
| 0.44 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.44 | 1 | [SparkTextFieldLayout](spark-sparktextfieldlayout.md) |
| 0.44 | 1 | [Autofill](spark-core-autofill.md) |
| 0.44 | 1 | [CardHeading](spark-cardheading.md) |
| 0.44 | 1 | [FadeInFadeOutWithScale](spark-fadeinfadeoutwithscale.md) |
| 0.44 | 1 | [IconPickerItem](spark-catalog-iconpickeritem.md) |
| 0.45 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.45 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.45 | 1 | [ProgressBarContainerUIView](../leboncoin-spark-ios/spark-progressbarcontaineruiview.md) |
| 0.45 | 1 | [Cell](spark-cell.md) |
| 0.45 | 1 | [CounterControls](spark-catalog-countercontrols.md) |
| 0.45 | 1 | [Popover](spark-popover.md) |
| 0.45 | 1 | [Ai](spark-ai.md) |
| 0.45 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.45 | 1 | [SparkTag](spark-sparktag.md) |
| 0.45 | 1 | [SparkUISpinner](../leboncoin-spark-ios/spark-sparkuispinner.md) |
| 0.45 | 1 | [CatalogTabs](spark-catalog-catalogtabs.md) |
| 0.45 | 1 | [ConfigedSegmentedControl](spark-catalog-configedsegmentedcontrol.md) |
| 0.45 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.46 | 1 | [PreviewWrapper](spark-core-previewwrapper.md) |
| 0.46 | 1 | [Circle](../ant-design-ant-design/antd-circle.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/snackbars/Snackbar.kt`
- Read on 2026-12-02
- Fingerprint `b7efe83d3e07`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
