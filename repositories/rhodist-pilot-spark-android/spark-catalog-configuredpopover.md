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
rhodist version: source-28849daf2d67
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

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: scope, intent, popoverState, isDismissButtonEnabled, popoverContentExample, popoverTriggerExample. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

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
