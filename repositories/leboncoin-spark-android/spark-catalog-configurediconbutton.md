---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/IconButtonsConfigurator.kt:ConfiguredIconButton
name: ConfiguredIconButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 63.26
dimensions:
  accessibility: 1
  api-design: 0.8571
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.375
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 0.1745
  versioning: null
findings: 12
failing:
  - boolean-input-hygiene
  - color-tokens
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - spacing-tokens
  - test-existence
  - theme-compatibility
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/ButtonsConfigurator.kt:ConfiguredButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/RebrandedIconButtonsConfigurator.kt:ConfiguredRebrandedIconButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/IconToggleButtonsConfigurator.kt:ConfiguredIconToggleButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/IconButton.kt:IconButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/buttons/ButtonsExamples.kt:ButtonToggle
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 653d1abfaf77
---

# ConfiguredIconButton

[← all components](../../README.md) · 63.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ConfiguredIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ConfiguredIconButton"]{1.000, 0.174, 0.857, 0.375, 0.000, 0.333, 1.000, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 4 | 17%, below threshold |
| API Design | 0.10 | 70% | 5 of 6 | 86% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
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
| Boolean inputs | API Design | 0% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: isEnabled / isLoading. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, style, contentDescription, onClick, size, intent, isEnabled, isLoading, icon. |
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

7 elements, nested 3 deep: 5 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Surface                   1 styles
└─ Box                    1 styles, 1 hardcoded
   ├─ IconButtonFilled    when style is 'Filled'  ·  clickable  ·  disabled="(dynamic)"
   ├─ IconButtonOutlined  when style is 'Outlined'  ·  clickable  ·  disabled="(dynamic)"
   ├─ IconButtonTinted    when style is 'Tinted'  ·  clickable  ·  disabled="(dynamic)"
   ├─ IconButtonGhost     when style is 'Ghost'  ·  clickable  ·  disabled="(dynamic)"
   └─ IconButtonContrast  when style is 'Contrast'  ·  clickable  ·  disabled="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Box** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [IconButtonContrast](spark-iconbuttoncontrast.md) | — | 92.2 |
| [IconButtonFilled](spark-iconbuttonfilled.md) | — | 91.5 |
| [IconButtonGhost](spark-iconbuttonghost.md) | — | 92.2 |
| [IconButtonOutlined](spark-iconbuttonoutlined.md) | — | 91.5 |
| [IconButtonTinted](spark-iconbuttontinted.md) | — | 91.5 |

## How it compares

```mermaid
quadrantChart
    title ConfiguredIconButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ConfiguredIconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfiguredButton: [0.82, 0.50]
    ConfiguredRebrandedIconButton: [0.22, 0.36]
    ConfiguredIconToggleButton: [0.19, 0.50]
    IconButton: [0.14, 0.63]
    ButtonToggle: [0.14, 0.61]
    SparkChip: [0.12, 0.77]
    IconButtonContrast +1 tied: [0.09, 0.90]
    IconButtonFilled +2 tied: [0.08, 0.89]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.08 | 1 | [ConfiguredButton](spark-catalog-configuredbutton.md) |
| 0.33 | 1 | [ConfiguredRebrandedIconButton](spark-catalog-configuredrebrandediconbutton.md) |
| 0.34 | 1 | [ConfiguredIconToggleButton](spark-catalog-configuredicontogglebutton.md) |
| 0.36 | 1 | [IconButton](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.36 | 1 | [ButtonToggle](spark-catalog-buttontoggle.md) |
| 0.37 | 1 | [SparkChip](spark-sparkchip.md) |
| 0.38 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.38 | 3 | [IconButtonFilled](spark-iconbuttonfilled.md), [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.39 | 1 | [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) |
| 0.39 | 1 | [TextFieldIconButton](spark-textfieldiconbutton.md) |
| 0.40 | 1 | [RouteToRebrandedButton](spark-routetorebrandedbutton.md) |
| 0.40 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.40 | 2 | [ButtonContrast](spark-buttoncontrast.md), [ButtonGhost](spark-buttonghost.md) |
| 0.40 | 1 | [SparkChipSelectable](spark-sparkchipselectable.md) |
| 0.41 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.41 | 1 | [SparkButton](spark-sparkbutton.md) |
| 0.41 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.41 | 1 | [SparkIconButton](spark-sparkiconbutton.md) |
| 0.41 | 2 | [Checkbox](spark-checkbox.md), [Standalone](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.42 | 1 | [SegmentWrapper](spark-segmentwrapper.md) |
| 0.42 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |
| 0.42 | 1 | [ButtonOutlined](spark-buttonoutlined.md) |
| 0.42 | 1 | [ConfiguredHighlightedCard](spark-catalog-configuredhighlightedcard.md) |
| 0.42 | 1 | [ButtonTinted](spark-buttontinted.md) |
| 0.43 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.43 | 1 | [CheckboxLabelled](spark-checkboxlabelled.md) |
| 0.43 | 1 | [ConfiguredRebrandedButton](spark-catalog-configuredrebrandedbutton.md) |
| 0.43 | 1 | [TextLinkButton](spark-textlinkbutton.md) |
| 0.43 | 1 | [ConfigedTag](spark-catalog-configedtag.md) |
| 0.43 | 2 | [SparkButtonText](spark-sparkbuttontext.md), [SparkButtonUnderlined](spark-sparkbuttonunderlined.md) |
| 0.43 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.43 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.43 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/IconButtonsConfigurator.kt`
- Read on 2026-12-02
- Fingerprint `653d1abfaf77`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
