---
name: IconButton
repository: rhodist-pilot/acme-design-system
source: src/IconButton/IconButton.tsx
framework: React
written or installed: written
owner: none
score: 61.96
findings:
  - border tokens
  - color tokens
  - component description
  - edge case coverage
  - element access
  - few hardcoded values
  - input defaults
  - input documentation
  - input naming
  - labels from page
  - null tolerance
  - spacing tokens
  - state coverage
  - style overrides
  - test existence
  - theme compatibility
  - token resolution safety
  - usage examples
  - usage guidance
very similar components:
  - RepeatableIconButton
component version: 2.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# IconButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["IconButton"]{0.8421, 0.4204, 0.6945, 0.1857, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.5000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: variant, disabled, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Token fallbacks.** The styles have 5 design token references with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._
- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Hardcoded values.** The styles contain 5 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: icon (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Performance

- **Dependency weight.** The component brings in 0.4 KB of code from outside its repository, mostly from clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title IconButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconButton · acme/react: [0.93, 0.50] radius: 8, color: #1a7f37
    RepeatableIconButton: [0.76, 0.73]
    AddButton: [0.66, 0.74]
    CalendarDay: [0.65, 0.55]
    CalendarNextButton: [0.65, 0.58]
    CalendarPrevButton: [0.65, 0.58]
    ChipDashed: [0.64, 0.96]
    FilledIconButton: [0.64, 0.92]
    IconButton · spark: [0.64, 0.92]
```

The most similar is RepeatableIconButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RepeatableIconButton](../rhodist-pilot-spark-android/spark-repeatableiconbutton.md) | spark | Jetpack Compose | 75.8 | Both are buttons. Both have a button that can carry a label, be disabled and be pressed. | Only this one has a button that can show content. |
| [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) | @rc-component/tabs | React | 76.2 | Both are buttons. Both have a button that can carry a label, show content and be pressed. | Only this one has a button that can be disabled. Only AddButton can appear only sometimes. |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 64.8 | Both are buttons. Both have a button that can carry a label, be disabled, show content and be pressed. | Only CalendarDay can appear only sometimes, has a button that can take focus, and has room for content in a button. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can carry a label, be disabled, show content and be pressed. | Only CalendarNextButton can appear only sometimes, has a button that can take focus, and has room for content in a button. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can carry a label, be disabled, show content and be pressed. | Only CalendarPrevButton can appear only sometimes, has a button that can take focus, and has room for content in a button. |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both have a button that can be disabled, show content and be pressed. | Only this one has a button that can carry a label. Only ChipDashed has room for content in a button. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled, show content and be pressed. | Only this one has a button that can carry a label. Only FilledIconButton has room for content in a button. |
| [IconButton · spark](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled, show content and be pressed. | Only this one has a button that can carry a label. Only IconButton · spark has room for content in a button. |
