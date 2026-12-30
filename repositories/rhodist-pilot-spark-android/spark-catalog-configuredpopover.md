---
name: ConfiguredPopover
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/popover/PopoverConfigurator.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 60.95
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - pluralization
  - style overrides
  - test existence
  - text overflow handling
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ConfiguredPopover

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConfiguredPopover
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ConfiguredPopover"]{1.0000, 1.0000, 0.7500, 0.3750, 0.0000, 0.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: scope, intent, popoverState, isDismissButtonEnabled, popoverContentExample, popoverTriggerExample. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["IconButtonFilled"] --> c["ConfiguredPopover"]
  p1["Illustration"] --> c
  p2["Popover"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ConfiguredPopover
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConfiguredPopover: [0.93, 0.50] radius: 8, color: #1a7f37
    DisplayModeToggleButton: [0.50, 0.70]
    BaseSparkButton: [0.49, 0.89]
    IconButtonWithTooltip: [0.48, 0.64]
    ButtonContrast: [0.47, 0.97]
    ButtonFilled: [0.47, 0.97]
    ButtonGhost: [0.47, 0.97]
    ButtonIntentScenario: [0.47, 0.49]
    ButtonLoadingScenario: [0.47, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DisplayModeToggleButton](../compose-material3/material3-displaymodetogglebutton.md) | material3 | Jetpack Compose | 72.7 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only this one has a list, text and room for content. Only DisplayModeToggleButton has text that can show content, and has an image in a button. Not found in either: what it is for. |
| [BaseSparkButton](spark-basesparkbutton.md) | spark | Jetpack Compose | 84.1 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only this one has text in a tooltip, a tooltip and a list. Only BaseSparkButton has a progress bar in a button, an image in a button and room for content in a button. Not found in this one: what it is for. |
| [IconButtonWithTooltip](../compose-material3/material3-iconbuttonwithtooltip.md) | material3 | Jetpack Compose | 69.6 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only this one can appear only sometimes, and has a list and text. Only IconButtonWithTooltip has text that can show content, and has an image in a button. Not found in either: what it is for. |
| [ButtonContrast](spark-buttoncontrast.md) | spark | Jetpack Compose | 90.8 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only this one has text in a tooltip, a tooltip and a list. Only ButtonContrast has a progress bar in a button, an image in a button and room for content in a button. Not found in this one: what it is for. |
| [ButtonFilled](spark-buttonfilled.md) | spark | Jetpack Compose | 93.3 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only this one has text in a tooltip, a tooltip and a list. Only ButtonFilled has a progress bar in a button, an image in a button and room for content in a button. Not found in this one: what it is for. |
| [ButtonGhost](spark-buttonghost.md) | spark | Jetpack Compose | 92.8 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only this one has text in a tooltip, a tooltip and a list. Only ButtonGhost has a progress bar in a button, an image in a button and room for content in a button. Not found in this one: what it is for. |
| [ButtonIntentScenario](spark-catalog-buttonintentscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only this one has text in a tooltip, a tooltip and a list. Only ButtonIntentScenario has a progress bar in a button, an image in a button and room for content in a button. Not found in this one: what it is for. |
| [ButtonLoadingScenario](spark-catalog-buttonloadingscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both can be disabled and be pressed, and have an image that can show an image or media and carry a label. | Only this one has text in a tooltip, a tooltip and a list. Only ButtonLoadingScenario has a progress bar in a button, an image in a button and room for content in a button. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
