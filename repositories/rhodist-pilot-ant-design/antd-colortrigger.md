---
name: ColorTrigger
repository: rhodist-pilot/ant-design
source: components/color-picker/components/ColorTrigger.tsx
framework: React
written or installed: written
owner: none
score: 63.12
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ColorTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ColorTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ColorTrigger"]{1.0000, 0.7000, 0.2143, 0.0000, 0.5000, 0.9625, 1.0000, 1.0000, 0.1111, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, disabled, format, color, open, showText, className, style, classNames, styles, onClick, onMouseEnter, onMouseLeave, activeIndex. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 65.0 KB of code from outside its repository, mostly from @rc-component/util, @rc-component/color-picker, @ant-design/fast-color. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ColorBlock"] --> c["ColorTrigger"]
  p1["ColorClear"] --> c
  c --> u0["ColorPicker"]
```

**Components built on ColorTrigger**

- [ColorPicker](antd-colorpicker.md)

## Similarity

```mermaid
quadrantChart
    title ColorTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ColorTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectDemoCustomValue: [0.73, 0.44]
    ColorPicker: [0.69, 0.81]
    PanelPicker: [0.64, 0.56]
    ColorClear: [0.60, 0.52]
    ColorPickerPanel: [0.60, 0.59]
    NudgerForm: [0.51, 0.86]
    Nudger: [0.50, 0.87]
    SparkNudger: [0.50, 0.79]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectDemoCustomValue](../rhodist-pilot-bits-ui/docs-selectdemocustomvalue.md) | docs | Svelte | 59.5 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Not found in either: what it is for. |
| [ColorPicker](antd-colorpicker.md) | antd | React | 81.6 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Only ColorPicker has room for content in text and room for content. Not found in either: what it is for. |
| [PanelPicker](antd-panelpicker.md) | antd | React | 66.6 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Only PanelPicker has room for content. Not found in either: what it is for. |
| [ColorClear](antd-colorclear.md) | antd | React | 64.2 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Only this one can appear only sometimes, and has text that can show content. Not found in this one: what it is for. |
| [ColorPickerPanel](antd-colorpickerpanel.md) | antd | React | 68.6 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Only ColorPickerPanel has text in a separator, a separator and room for content in text. Not found in either: what it is for. |
| [NudgerForm](../rhodist-pilot-spark-android/spark-nudgerform.md) | spark | Jetpack Compose | 84.7 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only this one has a button that can respond to keys. Not found in either: what it is for. |
| [Nudger](../rhodist-pilot-spark-android/spark-nudger.md) | spark | Jetpack Compose | 85.4 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only this one has a button that can respond to keys. Not found in either: what it is for. |
| [SparkNudger](../rhodist-pilot-spark-android/spark-sparknudger.md) | spark | Jetpack Compose | 80.6 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only this one has a button that can respond to keys. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
