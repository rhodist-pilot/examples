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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._
- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Design Token Compliance

- **Token resolution safety.** 4 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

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
