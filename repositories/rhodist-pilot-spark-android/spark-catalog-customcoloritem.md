---
name: CustomColorItem
repository: rhodist-pilot/spark-android
source: spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/ColorSelector.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 53.9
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
  - text overflow handling
  - theme compatibility
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CustomColorItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CustomColorItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["CustomColorItem"]{0.6667, 0.8678, 0.8000, 0.0714, 0.0000, 0.0000, 0.9989, 1.0000, 0.5714, 0.0000, 0.3750, 1.0000}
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
- **Input documentation.** Undocumented inputs: isSelected, onClick, color. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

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
    title CustomColorItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CustomColorItem: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxUIView: [0.30, 0.89]
    ClearButton: [0.30, 0.90]
    ResizeButton: [0.30, 0.72]
    ButtonSlottable · repo/ssr-testing: [0.27, 0.58]
    ButtonSlottable · repo/ssr-testing: [0.27, 0.58]
    ConditionalPortal: [0.26, 0.57]
    Page: [0.26, 0.26]
    AvatarTest: [0.24, 0.89]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxUIView](../rhodist-pilot-spark-ios/spark-checkboxuiview.md) | Spark | UIKit | 77.0 | Both can be pressed, and have text. | Not found in this one: what it is for. |
| [ClearButton](../rhodist-pilot-spark-ios/sparkcomponentformfield-clearbutton.md) | SparkComponentFormField | SwiftUI | 77.7 | Both can be pressed, and have text. | Not found in this one: what it is for. |
| [ResizeButton](../rhodist-pilot-naive-ui/naive-ui-resizebutton.md) | naive-ui | Vue | 66.9 | Both can be pressed, and have text. | Not found in this one: what it is for. |
| [ButtonSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonslottable.md) | @repo/ssr-testing | React | 58.9 | Both can be pressed, and have text. | Only ButtonSlottable · @repo/ssr-testing can show content, and has room for content in a button. Not found in this one: what it is for. |
| [ButtonSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonslottable.md) | @repo/ssr-testing | React | 58.9 | Both can be pressed, and have text. | Only ButtonSlottable · @repo/ssr-testing can show content, and has room for content in a button. Not found in this one: what it is for. |
| [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) | @repo/ssr-testing | React | 58.3 | Both can be pressed, and have text. | Only ConditionalPortal can appear only sometimes. Not found in either: what it is for. |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-portal-page-page.md) | @repo/ssr-testing | React | 39.3 | Both can be pressed, and have text. | Only Page can appear only sometimes. Not found in either: what it is for. |
| [AvatarTest](../rhodist-pilot-bits-ui/tests-avatartest.md) | tests | Svelte | 77.1 | Both can be pressed. | Only this one has text. Only AvatarTest has a button in a main. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
