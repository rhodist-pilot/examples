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
rhodist version: source-42e1f44fabbe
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

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 11 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, rootClassName, options, disabled, classNames, styles, id, className, style, value, defaultValue, onChange, multiple. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 325.9 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 76663 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 13006 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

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
