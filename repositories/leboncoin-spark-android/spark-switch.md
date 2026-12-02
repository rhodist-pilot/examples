---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:Switch
name: Switch
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 90.83
dimensions:
  accessibility: 1
  api-design: 0.9063
  code-quality: 0.942
  composition: 0.75
  dependencies: 1
  documentation: 0.875
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 7
failing:
  - composed-content
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - small-files
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:Standalone
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonContrast.kt:IconToggleButtonContrast
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonFilled.kt:IconToggleButtonFilled
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonGhost.kt:IconToggleButtonGhost
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonOutlined.kt:IconToggleButtonOutlined
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f02948160c8e
---

# Switch

[← all components](../../README.md) · 90.8 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title Switch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Switch"]{1.000, 1.000, 0.906, 0.875, 0.892, 0.333, 0.942, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 1 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 91% |
| Documentation | 0.10 | 70% | 5 of 7 | 88% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 94% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| File size | Code Quality | 65% | The component is small enough to read in one sitting. | The component is 509 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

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

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkSwitch  toggleableState="(dynamic)"  ·  disabled="(dynamic)"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkSwitch](spark-sparkswitch.md) | — | 82.4 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Switch
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Switch +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    IconToggleButtonContrast +4 tied: [0.82, 0.50]
    IconToggleButton: [0.54, 0.27]
    FilledIconToggleButton +1 tied: [0.41, 0.27]
    OutlinedIconToggleButton: [0.40, 0.31]
    Card: [0.27, 0.52]
    SparkSwitch: [0.24, 0.10]
    SwitchLabelled: [0.17, 0.44]
    RangeSlider: [0.08, 0.32]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) |
| 0.08 | 5 | [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](spark-icontogglebuttontinted.md) |
| 0.17 | 1 | [IconToggleButton](spark-icontogglebutton.md) |
| 0.20 | 2 | [FilledIconToggleButton](spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](spark-filledtonalicontogglebutton.md) |
| 0.21 | 1 | [OutlinedIconToggleButton](spark-outlinedicontogglebutton.md) |
| 0.25 | 1 | [Card](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.26 | 1 | [SparkSwitch](spark-sparkswitch.md) |
| 0.28 | 1 | [SwitchLabelled](spark-switchlabelled.md) |
| 0.30 | 1 | [RangeSlider](spark-rangeslider.md) |
| 0.32 | 1 | [Nudger](spark-nudger.md) |
| 0.33 | 1 | [MenuCheckboxItem](../mui-base-ui/base-ui-react-menucheckboxitem.md) |
| 0.33 | 2 | [ChipOutlined](spark-chipoutlined.md), [ChipTinted](spark-chiptinted.md) |
| 0.33 | 2 | [InputForm](spark-inputform.md), [NudgerForm](spark-nudgerform.md) |
| 0.34 | 1 | [RatingFull](spark-ratingfull.md) |
| 0.34 | 1 | [RatingSimpleLarge](spark-ratingsimplelarge.md) |
| 0.34 | 1 | [Progressbar](spark-progressbar.md) |
| 0.35 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.35 | 1 | [Input](spark-input.md) |
| 0.35 | 1 | [SparkUIIcon](../leboncoin-spark-ios/spark-sparkuiicon.md) |
| 0.35 | 1 | [Circular](spark-circular.md) |
| 0.35 | 1 | [Spacer](spark-core-spacer.md) |
| 0.35 | 1 | [SwitchPair](spark-catalog-switchpair.md) |
| 0.35 | 1 | [Badge](spark-badge.md) |
| 0.35 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.35 | 1 | [Stepper](spark-stepper.md) |
| 0.35 | 1 | [AccessibleCounterText](spark-catalog-accessiblecountertext.md) |
| 0.35 | 1 | [TextFieldIconToggleButton](spark-textfieldicontogglebutton.md) |
| 0.36 | 1 | [RatingSimple](spark-ratingsimple.md) |
| 0.36 | 1 | [PreviewSwitch](../huntabyte-bits-ui/docs-previewswitch.md) |
| 0.36 | 1 | [Spinner](spark-spinner.md) |
| 0.36 | 1 | [LinearProgressIndicator](spark-linearprogressindicator.md) |
| 0.36 | 1 | [CircularProgressIndicator](spark-circularprogressindicator.md) |
| 0.36 | 1 | [SelectHiddenInput](../huntabyte-bits-ui/bits-ui-selecthiddeninput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt`
- Read on 2026-12-02
- Fingerprint `f02948160c8e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
