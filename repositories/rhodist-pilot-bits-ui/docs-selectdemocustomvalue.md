---
name: SelectDemoCustomValue
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/select-demo-custom-value.svelte
framework: Svelte
written or installed: written
owner: none
score: 59.45
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - error containment
  - import hygiene
  - pluralization
  - semantic elements
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SelectDemoCustomValue

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectDemoCustomValue
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SelectDemoCustomValue"]{0.8636, 1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.5000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 18.6 KB of code from outside its repository, mostly from phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CaretDoubleDown"] --> c["SelectDemoCustomValue"]
  p1["CaretDoubleUp"] --> c
  p2["CaretUpDown"] --> c
  p3["Check"] --> c
  p4["Palette"] --> c
  p5["Select.Content"] --> c
  p6["Select.Item"] --> c
  p7["Select.Portal"] --> c
  p8["Select.Root"] --> c
  p9["Select.ScrollDownButton"] --> c
  p10["5 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SelectDemoCustomValue
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectDemoCustomValue: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorTrigger: [0.73, 0.56]
    ColorPicker: [0.69, 0.87]
    PanelPicker: [0.64, 0.62]
    ColorClear: [0.60, 0.58]
    ColorPickerPanel: [0.60, 0.65]
    NudgerForm: [0.51, 0.92]
    Nudger: [0.50, 0.93]
    SparkNudger: [0.50, 0.85]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorTrigger](../rhodist-pilot-ant-design/antd-colortrigger.md) | antd | React | 63.1 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Not found in either: what it is for. |
| [ColorPicker](../rhodist-pilot-ant-design/antd-colorpicker.md) | antd | React | 81.6 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Only ColorPicker has room for content in text and room for content. Not found in either: what it is for. |
| [PanelPicker](../rhodist-pilot-ant-design/antd-panelpicker.md) | antd | React | 66.6 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Only PanelPicker has room for content. Not found in either: what it is for. |
| [ColorClear](../rhodist-pilot-ant-design/antd-colorclear.md) | antd | React | 64.2 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Only this one can appear only sometimes, and has text that can show content. Not found in this one: what it is for. |
| [ColorPickerPanel](../rhodist-pilot-ant-design/antd-colorpickerpanel.md) | antd | React | 68.6 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Only ColorPickerPanel has text in a separator, a separator and room for content in text. Not found in either: what it is for. |
| [NudgerForm](../rhodist-pilot-spark-android/spark-nudgerform.md) | spark | Jetpack Compose | 84.7 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only this one has a button that can respond to keys. Not found in either: what it is for. |
| [Nudger](../rhodist-pilot-spark-android/spark-nudger.md) | spark | Jetpack Compose | 85.4 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only this one has a button that can respond to keys. Not found in either: what it is for. |
| [SparkNudger](../rhodist-pilot-spark-android/spark-sparknudger.md) | spark | Jetpack Compose | 80.6 | Both have a button that can carry a label, be disabled and be pressed, and have text that can show content. | Only this one has a button that can respond to keys. Not found in either: what it is for. |
