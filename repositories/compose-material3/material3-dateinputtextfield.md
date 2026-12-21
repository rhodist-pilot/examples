---
name: DateInputTextField
repository: compose/material3
source: commonMain/androidx/compose/material3/DateInput.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 74.14
findings:
  - component description
  - controlled uncontrolled support
  - error containment
  - few inputs
  - few runtime dependencies
  - form integration
  - input documentation
  - input naming
  - loading state handling
  - rtl layout awareness
  - simple functions
  - small files
  - text overflow handling
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DateInputTextField

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DateInputTextField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DateInputTextField"]{1.0000, 1.0000, 0.7722, 0.0000, 0.4286, 0.9389, 1.0000, 0.2857, 0.5000, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, initialDateMillis, onDateSelectionChange, calendarModel, label, placeholder, inputIdentifier, dateInputValidator, dateInputFormat, locale, colors, focusRequester. _Effort: small._

#### Internationalization

- **Right-to-left layout.** Replace the physical directional property with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: label (slot), placeholder (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 340 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["LaunchedEffect"] --> c["DateInputTextField"]
```

## Similarity

```mermaid
quadrantChart
    title DateInputTextField
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DateInputTextField: [0.93, 0.50] radius: 8, color: #1a7f37
    MultilineTextField: [0.52, 0.67]
    SparkTextField: [0.52, 0.56]
    TextField: [0.52, 0.69]
    Field · fixture/feature-lit-base-class: [0.51, 0.74]
    TextFieldConfigurationItemView: [0.51, 0.60]
    RangeFields: [0.50, 0.21]
    Field · acme-field-views: [0.48, 0.48]
    Textarea: [0.47, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MultilineTextField](../rhodist-pilot-spark-android/spark-multilinetextfield.md) | spark | Jetpack Compose | 84.2 | Both are text fields. Both have a text field that can ask for a kind of keyboard, set how many lines it shows, change a value and hold a value. | Only this one has a text field that can carry a description, be marked invalid and show content. Only MultilineTextField has a text field that can submit a form, be read-only and be disabled. |
| [SparkTextField](../rhodist-pilot-spark-android/spark-sparktextfield.md) | spark | Jetpack Compose | 77.5 | Both are text fields. Both have a text field that can ask for a kind of keyboard, set how many lines it shows, change a value and hold a value. | Only this one has a text field that can carry a description, be marked invalid and show content. Only SparkTextField has a text field that can submit a form, be read-only and be disabled. |
| [TextField](../rhodist-pilot-spark-android/spark-textfield.md) | spark | Jetpack Compose | 85.5 | Both are text fields. Both have a text field that can ask for a kind of keyboard, set how many lines it shows, change a value and hold a value. | Only this one has a text field that can carry a description, be marked invalid and show content. Only TextField has a text field that can submit a form, be read-only and be disabled. |
| [Field · @fixture/feature-lit-base-class](../rhodist-pilot-known-components/fixture-feature-lit-base-class-field.md) | @fixture/feature-lit-base-class | Lit | 88.7 | Both are text fields. Both have a text field that can carry a description, be marked invalid, show a hint and change a value. | Only this one has a text field that can ask for a kind of keyboard, show content and set how many lines it shows. Only Field · @fixture/feature-lit-base-class has a text field that can react to focus and be disabled, and has text that can show content. |
| [TextFieldConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-textfieldconfigurationitemview.md) | SparkDemo | SwiftUI | 80.0 | Both are text fields. Both have a text field that can ask for a kind of keyboard, show a hint, change a value and hold a value. | Only this one has a text field that can carry a description, be marked invalid and show content. |
| [RangeFields](../rhodist-pilot-spark-android/spark-catalog-rangefields.md) | spark-catalog | Jetpack Compose | 56.7 | Both are text fields. Both have a text field that can ask for a kind of keyboard, show a hint, change a value and hold a value. | Only this one has a text field that can carry a description, be marked invalid and show content. |
| [Field · acme-field-views](../rhodist-pilot-known-components/acme-field-views-field.md) | acme-field-views | Android Views | 72.7 | Both are text fields. Both have a text field that can ask for a kind of keyboard, set how many lines it shows, change a value and hold a value. | Only this one has a text field that can carry a description, be marked invalid and show content. Only Field · acme-field-views has a text field that can carry a label. |
| [Textarea](../rhodist-pilot-spark-web/spark-ui-components-textarea.md) | @spark-ui/components | React | 81.1 | Both are text fields. Both have a text field that can carry a description, be marked invalid, show content and set how many lines it shows. | Only this one has a text field that can ask for a kind of keyboard and show a hint, and has room for content in a text field. Only Textarea has a text field that can work in a form, be required and respond to keys. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
