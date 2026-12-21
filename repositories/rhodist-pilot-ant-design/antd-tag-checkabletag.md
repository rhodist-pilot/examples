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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, children, icon, onChange, onClick, onKeyDown, disabled. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 325.9 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 70058 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 12065 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: icon (slot). _Effort: large._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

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
