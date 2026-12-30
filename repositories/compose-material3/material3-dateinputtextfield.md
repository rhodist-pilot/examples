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
rhodist version: source-253f0ffe9790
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, initialDateMillis, onDateSelectionChange, calendarModel, label, placeholder, inputIdentifier, dateInputValidator, dateInputFormat, locale, colors, focusRequester. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Right-to-left layout.** The layout has 1 style fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: label (slot), placeholder (slot). Rename them to match. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 340 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
