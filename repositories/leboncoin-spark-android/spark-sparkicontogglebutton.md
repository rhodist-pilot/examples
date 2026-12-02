---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButton.kt:SparkIconToggleButton
name: SparkIconToggleButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 75.38
dimensions:
  accessibility: 0.5294
  api-design: 0.8958
  code-quality: 0.8856
  composition: 0.75
  dependencies: 1
  documentation: 0.9375
  i18n: 0
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.6364
  versioning: null
findings: 12
failing:
  - color-tokens
  - composed-content
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - focus-management
  - input-defaults
  - keyboard-operability
  - semantic-elements
  - small-files
  - text-overflow-handling
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonContrast.kt:IconToggleButtonContrast
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonFilled.kt:IconToggleButtonFilled
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonGhost.kt:IconToggleButtonGhost
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonOutlined.kt:IconToggleButtonOutlined
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonTinted.kt:IconToggleButtonTinted
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: bd9738718732
---

# SparkIconToggleButton

[← all components](../../README.md) · 75.4 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkIconToggleButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkIconToggleButton"]{0.529, 0.636, 0.896, 0.938, 0.892, 0.333, 0.886, 1.000, 0.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 6 · 1 could not be checked | 53%, below threshold |
| Design Token Compliance | 0.12 | 60% | 4 of 5 | 64% |
| API Design | 0.10 | 70% | 5 of 7 | 90% |
| Documentation | 0.10 | 70% | 6 of 7 | 94% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 89% |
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
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Focus management | Accessibility | 0% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 31% | The component is small enough to read in one sitting. | The component is 712 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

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

6 elements, nested 4 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Box
└─ TooltipBox
   ├─ Surface       toggleableState="(dynamic)"  ·  disabled="(dynamic)"  ·  role="Checkbox"  ·  3 styles
   │  └─ Box        2 styles, 1 hardcoded
   └─ PlainTooltip
      └─ Text       text from computed
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Surface** — Interactive, with no accessible name.
- (!) **Surface** — Responds to pointer input but not to the keyboard.
- (~) **Box** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [TooltipBox](spark-tooltipbox.md) | — | 82.8 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md) | 90.8 |
| [IconToggleButtonFilled](spark-icontogglebuttonfilled.md) | 90.8 |
| [IconToggleButtonGhost](spark-icontogglebuttonghost.md) | 90.8 |
| [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md) | 90.8 |
| [IconToggleButtonTinted](spark-icontogglebuttontinted.md) | 90.8 |

## How it compares

```mermaid
quadrantChart
    title SparkIconToggleButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkIconToggleButton: [0.93, 0.50] radius: 8, color: #1a7f37
    IconToggleButtonContrast +4 tied: [0.82, 0.74]
    Standalone +1 tied: [0.68, 0.74]
    OutlinedIconToggleButton: [0.46, 0.67]
    FilledIconToggleButton +1 tied: [0.45, 0.66]
    Switch · acme/react: [0.42, 0.10]
    CustomStepper: [0.24, 0.45]
    SparkIconButton: [0.18, 0.45]
    TextFieldIconToggleButton: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 5 | [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](spark-icontogglebuttontinted.md) |
| 0.38 | 2 | [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md), [Switch · spark](spark-switch.md) |
| 0.39 | 1 | [OutlinedIconToggleButton](spark-outlinedicontogglebutton.md) |
| 0.39 | 2 | [FilledIconToggleButton](spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](spark-filledtonalicontogglebutton.md) |
| 0.39 | 1 | [Switch · @acme/react](../acme-design-system/acme-react-switch.md) |
| 0.39 | 1 | [CustomStepper](spark-catalog-customstepper.md) |
| 0.40 | 1 | [SparkIconButton](spark-sparkiconbutton.md) |
| 0.40 | 1 | [TextFieldIconToggleButton](spark-textfieldicontogglebutton.md) |
| 0.41 | 1 | [IconToggleButton](spark-icontogglebutton.md) |
| 0.41 | 1 | [ConfiguredIconToggleButton](spark-catalog-configuredicontogglebutton.md) |
| 0.41 | 1 | [ConfiguredSwitch](spark-catalog-configuredswitch.md) |
| 0.42 | 1 | [SparkSwitch](spark-sparkswitch.md) |
| 0.42 | 1 | [SparkNudger](spark-sparknudger.md) |
| 0.43 | 1 | [SwitchLabelled](spark-switchlabelled.md) |
| 0.43 | 1 | [IconButton](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.44 | 1 | [Checkbox](../acme-design-system/acme-react-checkbox.md) |
| 0.44 | 1 | [ConfiguredRating](spark-catalog-configuredrating.md) |
| 0.44 | 2 | [ShapeItem · spark-catalog](spark-catalog-shapeitem.md), [ShapeItem · spark-core](spark-core-shapeitem.md) |
| 0.44 | 1 | [CircularSmall](spark-circularsmall.md) |
| 0.45 | 1 | [SnackbarUIView](../leboncoin-spark-ios/spark-snackbaruiview.md) |
| 0.45 | 1 | [SparkChipSelectable](spark-sparkchipselectable.md) |
| 0.45 | 1 | [Card](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.45 | 1 | [SparkChip](spark-sparkchip.md) |
| 0.45 | 2 | [SparkUIRatingDisplay](../leboncoin-spark-ios/spark-sparkuiratingdisplay.md), [SparkUIXXX](../leboncoin-spark-ios/spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.45 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.45 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.46 | 1 | [Cell](spark-cell.md) |
| 0.46 | 1 | [SparkUISegmentedGauge](../leboncoin-spark-ios/spark-sparkuisegmentedgauge.md) |
| 0.46 | 1 | [PreviewFile](spark-previewfile.md) |
| 0.46 | 1 | [ProgressBarContainerUIView](../leboncoin-spark-ios/spark-progressbarcontaineruiview.md) |
| 0.46 | 1 | [Indicator](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.46 | 1 | [SparkRating](spark-sparkrating.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButton.kt`
- Read on 2026-12-02
- Fingerprint `bd9738718732`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
