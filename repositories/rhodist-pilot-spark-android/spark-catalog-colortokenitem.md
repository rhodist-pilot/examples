---
name: ColorTokenItem
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/ColorSelector.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 54.29
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few hardcoded values
  - few runtime dependencies
  - input documentation
  - loading state handling
  - pluralization
  - semantic elements
  - small files
  - spacing tokens
  - state coverage
  - style overrides
  - test existence
  - theme compatibility
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ColorTokenItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ColorTokenItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ColorTokenItem"]{0.6667, 0.8678, 0.8000, 0.0714, 0.0000, 0.0000, 0.9989, 1.0000, 0.6667, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: colorOption, isSelected, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Code Quality

- **File size.** The component is 304 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ColorTokenItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ColorTokenItem: [0.93, 0.50] radius: 8, color: #1a7f37
    TextLinkView: [0.52, 0.94]
    AvatarLetterState: [0.48, 0.90]
    DropShadowItemView: [0.48, 0.77]
    SparkAvatarUser: [0.45, 0.95]
    DropShadowView: [0.42, 0.91]
    ClickableText: [0.41, 0.97]
    PreviewFileTexts: [0.41, 0.97]
    SparkText: [0.41, 0.68]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextLinkView](../rhodist-pilot-spark-ios/sparkcomponenttextlink-textlinkview.md) | SparkComponentTextLink | SwiftUI | 80.9 | Both can be pressed, and have text that can set how many lines it shows. | Only TextLinkView can appear only sometimes. Not found in this one: what it is for. |
| [AvatarLetterState](spark-avatarletterstate.md) | spark | Jetpack Compose | 78.1 | Both have text that can set how many lines it shows. | Only this one can be pressed. Not found in either: what it is for. |
| [DropShadowItemView](../rhodist-pilot-spark-ios/sparkdemo-dropshadowitemview.md) | SparkDemo | SwiftUI | 70.5 | Both have text that can set how many lines it shows. | Only this one can be pressed. Not found in either: what it is for. |
| [SparkAvatarUser](spark-sparkavataruser.md) | spark | Jetpack Compose | 81.4 | Both have text that can set how many lines it shows. | Only this one can be pressed. Only SparkAvatarUser can appear only sometimes and show content. Not found in either: what it is for. |
| [DropShadowView](../rhodist-pilot-spark-ios/sparkdemo-dropshadowview.md) | SparkDemo | SwiftUI | 78.8 | Both have text that can set how many lines it shows. | Only this one can be pressed. Only DropShadowView can appear only sometimes, and has a list in a region. Not found in this one: what it is for. |
| [ClickableText](../compose-foundation/foundation-clickabletext.md) | foundation | Jetpack Compose | 85.9 | Both have text that can set how many lines it shows. | Only this one can be pressed. Only ClickableText has text that can show content. Not found in this one: what it is for. |
| [PreviewFileTexts](spark-previewfiletexts.md) | spark | Jetpack Compose | 82.3 | Both have text that can set how many lines it shows. | Only this one can be pressed. Only PreviewFileTexts has text that can show content. Not found in either: what it is for. |
| [SparkText](spark-core-sparktext.md) | spark-core | Jetpack Compose | 65.1 | Both have text that can set how many lines it shows. | Only this one can be pressed. Only SparkText has text that can show content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
