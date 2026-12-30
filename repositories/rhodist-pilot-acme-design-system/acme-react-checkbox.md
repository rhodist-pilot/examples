---
name: Checkbox
repository: rhodist-pilot/acme-design-system
source: src/Checkbox/Checkbox.tsx
framework: React
written or installed: written
owner: none
score: 64.78
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few hardcoded values
  - form field name
  - form integration
  - labels from page
  - spacing tokens
  - state coverage
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - token resolution safety
  - usage examples
  - usage guidance
very similar components: none
component version: 2.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Checkbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Checkbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Checkbox"]{0.5625, 0.7947, 0.8125, 0.3571, 0.0000, 1.0000, 1.0000, 1.0000, 0.6667, 1.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._
- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Design Token Compliance

- **Token fallbacks.** The styles have 4 design token references with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title Checkbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Checkbox · acme/react: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox · material3: [0.68, 0.81]
    Checkbox · spark: [0.68, 0.96]
    SparkCheckbox: [0.68, 0.78]
    Standalone: [0.68, 0.96]
    TriStateCheckbox: [0.68, 0.80]
    ConfigedCheckbox: [0.62, 0.57]
    CheckboxLabelled: [0.57, 0.90]
    Tag.CheckableTag: [0.52, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Checkbox · material3](../compose-material3/material3-checkbox.md) | material3 | Jetpack Compose | 83.6 | Both are checkboxes. Both have a checkbox that can be disabled, change a value and be on or off. | Only this one has text that can show content. Only Checkbox · material3 has a checkbox that can be pressed. |
| [Checkbox · spark](../rhodist-pilot-spark-android/spark-checkbox.md) | spark | Jetpack Compose | 92.6 | Both are checkboxes. Both have a checkbox that can be disabled, change a value and be on or off. | Only this one has text that can show content. Only Checkbox · spark has a checkbox that can be pressed. |
| [SparkCheckbox](../rhodist-pilot-spark-android/spark-sparkcheckbox.md) | spark | Jetpack Compose | 81.6 | Both are checkboxes. Both have a checkbox that can be disabled, change a value and be on or off. | Only this one has text that can show content. Only SparkCheckbox has a checkbox that can be pressed. |
| [Standalone](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) | spark | Jetpack Compose | 92.3 | Both are checkboxes. Both have a checkbox that can be disabled, change a value and be on or off. | Only this one has text that can show content. Only Standalone has a checkbox that can be pressed. |
| [TriStateCheckbox](../compose-material3/material3-tristatecheckbox.md) | material3 | Jetpack Compose | 83.0 | Both are checkboxes. Both have a checkbox that can be disabled, change a value and be on or off. | Only this one has text that can show content. Only TriStateCheckbox has a checkbox that can be pressed. |
| [ConfigedCheckbox](../rhodist-pilot-spark-android/spark-catalog-configedcheckbox.md) | spark-catalog | Jetpack Compose | 68.7 | Both are checkboxes. Both have a checkbox that can be disabled, change a value and be on or off, and have text that can show content. | Only ConfigedCheckbox can appear only sometimes, and has a checkbox that can be marked invalid and be pressed. |
| [CheckboxLabelled](../rhodist-pilot-spark-android/spark-checkboxlabelled.md) | spark | Jetpack Compose | 88.8 | Both are checkboxes. Both have a checkbox that can be disabled, change a value and be on or off. | Only this one has text. Only CheckboxLabelled has a checkbox that can be marked invalid and be pressed, and has room for content. |
| [Tag.CheckableTag](../rhodist-pilot-ant-design/antd-tag-checkabletag.md) | antd | React | 79.3 | Both are checkboxes. Both have a checkbox that can be disabled, change a value and be on or off, and have text that can show content. | Only this one has text. Only Tag.CheckableTag has a checkbox that can show content, respond to keys and be pressed. |
