---
name: Tag.CheckableTagGroup
repository: rhodist-pilot/ant-design
source: components/tag/CheckableTagGroup.tsx
framework: React
written or installed: written
owner: none
score: 78.72
findings:
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - Tag.CheckableTag
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Tag.CheckableTagGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tag.CheckableTagGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Tag.CheckableTagGroup"]{1.0000, 1.0000, 0.8143, 0.2143, 0.8000, 0.5000, 1.0000, 1.0000, 0.8000, 0.0769, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 11 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, rootClassName, options, disabled, classNames, styles, id, className, style, value, defaultValue, onChange, multiple. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 325.9 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 76.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 13.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["CheckableTag"] --> c["Tag.CheckableTagGroup"]
```

## Similarity

```mermaid
quadrantChart
    title Tag.CheckableTagGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tag.CheckableTagGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    Tag.CheckableTag: [0.88, 0.51]
    BodyCheckbox: [0.69, 0.21]
    Checkbox · naive-ui: [0.69, 0.27]
    TreeNodeCheckbox: [0.62, 0.34]
    CheckboxTrigger: [0.59, 0.31]
    ConfigedCheckbox: [0.55, 0.33]
    Checkbox · material3: [0.55, 0.58]
    Checkbox · spark: [0.55, 0.73]
```

The most similar is Tag.CheckableTag. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tag.CheckableTag](antd-tag-checkabletag.md) | antd | React | 79.3 | Both are checkboxes. Both have a checkbox that can show content, respond to keys, be disabled and be pressed. | Only this one can appear only sometimes. |
| [BodyCheckbox](../rhodist-pilot-naive-ui/naive-ui-bodycheckbox.md) | naive-ui | Vue | 61.4 | Both are checkboxes. Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | Only this one has a checkbox that can show content and be disabled. Only BodyCheckbox has a checkbox that can carry a label. |
| [Checkbox · naive-ui](../rhodist-pilot-naive-ui/naive-ui-checkbox.md) | naive-ui | Vue | 65.0 | Both are checkboxes. Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | Only this one has a checkbox that can show content and be disabled. Only Checkbox · naive-ui has a checkbox that can carry a label. |
| [TreeNodeCheckbox](../rhodist-pilot-naive-ui/naive-ui-treenodecheckbox.md) | naive-ui | Vue | 68.9 | Both are checkboxes. Both have a checkbox that can respond to keys, be pressed, take focus and change a value. | Only this one has a checkbox that can show content and be disabled. Only TreeNodeCheckbox has a checkbox that can carry a label, and has a checkbox in text and text. |
| [CheckboxTrigger](../rhodist-pilot-primitives/radix-ui-react-checkbox-checkboxtrigger.md) | @radix-ui/react-checkbox | React | 67.3 | Both are checkboxes. Both have a checkbox that can show content, respond to keys, be disabled and be pressed. | Only this one has a checkbox that can take focus, has text that can show content, and has text in a checkbox. Only CheckboxTrigger has a checkbox that can be required and hold a value. |
| [ConfigedCheckbox](../rhodist-pilot-spark-android/spark-catalog-configedcheckbox.md) | spark-catalog | Jetpack Compose | 68.7 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can respond to keys and take focus, and has text in a checkbox. Only ConfigedCheckbox has a checkbox that can be marked invalid, and has text and room for content. |
| [Checkbox · material3](../compose-material3/material3-checkbox.md) | material3 | Jetpack Compose | 83.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can show content, respond to keys and take focus. |
| [Checkbox · spark](../rhodist-pilot-spark-android/spark-checkbox.md) | spark | Jetpack Compose | 92.6 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed, change a value and be on or off. | Only this one has a checkbox that can show content, respond to keys and take focus. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
