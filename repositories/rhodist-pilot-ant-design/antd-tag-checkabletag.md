---
name: Tag.CheckableTag
repository: rhodist-pilot/ant-design
source: components/tag/CheckableTag.tsx
framework: React
written or installed: written
owner: none
score: 79.27
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - form integration
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - semantic elements
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - Tag.CheckableTagGroup
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Tag.CheckableTag

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tag.CheckableTag
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Tag.CheckableTag"]{0.8800, 1.0000, 0.7875, 0.2429, 0.8000, 0.5000, 1.0000, 1.0000, 1.0000, 0.3333, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, style, children, icon, onChange, onClick, onKeyDown, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 325.9 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 70.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 12.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: icon (slot). Rename them to match. _Effort: large._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Tag.CheckableTag"] --> u0["Tag.CheckableTagGroup"]
```

**Components built on Tag.CheckableTag**

- [Tag.CheckableTagGroup](antd-tag-checkabletaggroup.md)

## Similarity

```mermaid
quadrantChart
    title Tag.CheckableTag
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tag.CheckableTag: [0.93, 0.50] radius: 8, color: #1a7f37
    Tag.CheckableTagGroup: [0.88, 0.49]
    BodyCheckbox: [0.69, 0.20]
    Checkbox · naive-ui: [0.69, 0.26]
    TreeNodeCheckbox: [0.62, 0.33]
    CheckboxTrigger: [0.60, 0.30]
    Checkbox · material3: [0.56, 0.57]
    Checkbox · spark: [0.56, 0.72]
    SparkCheckbox: [0.56, 0.54]
```

The most similar is Tag.CheckableTagGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tag.CheckableTagGroup](antd-tag-checkabletaggroup.md) | antd | React | 78.7 | Both are checkboxes. Both have a checkbox that can show content, respond to keys, be disabled and be pressed. | Only Tag.CheckableTagGroup can appear only sometimes. |
| [BodyCheckbox](../rhodist-pilot-naive-ui/naive-ui-bodycheckbox.md) | naive-ui | Vue | 61.4 | Both are checkboxes. Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | Only this one has a checkbox that can show content and be disabled. Only BodyCheckbox can appear only sometimes, and has a checkbox that can carry a label. |
| [Checkbox · naive-ui](../rhodist-pilot-naive-ui/naive-ui-checkbox.md) | naive-ui | Vue | 65.0 | Both are checkboxes. Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | Only this one has a checkbox that can show content and be disabled. Only Checkbox · naive-ui can appear only sometimes, and has a checkbox that can carry a label. |
| [TreeNodeCheckbox](../rhodist-pilot-naive-ui/naive-ui-treenodecheckbox.md) | naive-ui | Vue | 68.9 | Both are checkboxes. Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | Only this one has a checkbox that can show content and be disabled. Only TreeNodeCheckbox can appear only sometimes, has a checkbox that can carry a label, and has a checkbox in text. |
| [CheckboxTrigger](../rhodist-pilot-primitives/radix-ui-react-checkbox-checkboxtrigger.md) | @radix-ui/react-checkbox | React | 67.3 | Both are checkboxes. Both have a checkbox that can show content, respond to keys, be disabled and be pressed. | Only this one has a checkbox that can take focus, has text that can show content, and has text in a checkbox. Only CheckboxTrigger has a checkbox that can be required and hold a value. |
| [Checkbox · material3](../compose-material3/material3-checkbox.md) | material3 | Jetpack Compose | 83.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can show content, respond to keys and take focus. |
| [Checkbox · spark](../rhodist-pilot-spark-android/spark-checkbox.md) | spark | Jetpack Compose | 92.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can show content, respond to keys and take focus. |
| [SparkCheckbox](../rhodist-pilot-spark-android/spark-sparkcheckbox.md) | spark | Jetpack Compose | 81.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can show content, respond to keys and take focus. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
