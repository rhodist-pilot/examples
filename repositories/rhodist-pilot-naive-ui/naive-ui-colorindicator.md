---
name: ColorIndicator
repository: rhodist-pilot/naive-ui
source: src/heatmap/src/ColorIndicator.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 64.03
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ColorIndicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ColorIndicator
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ColorIndicator"]{1.0000, 0.7500, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: colors. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: colors, clsPrefix. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: colors. Add a type to each one. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["ColorIndicator"] --> u0["Heatmap"]
```

**Components built on ColorIndicator**

- [Heatmap](naive-ui-heatmap.md)

## Similarity

```mermaid
quadrantChart
    title ColorIndicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ColorIndicator: [0.93, 0.50] radius: 8, color: #1a7f37
    DataAttrsValueContentMobile: [0.57, 0.43]
    Divider.Content: [0.57, 0.77]
    PropsTypeContentMobile: [0.57, 0.37]
    RatingDisplay.Count: [0.57, 0.73]
    RatingDisplay.Value: [0.57, 0.76]
    Select.Value: [0.57, 0.79]
    AvatarFallback: [0.54, 0.44]
    CheckboxGroupLabel: [0.54, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DataAttrsValueContentMobile](../rhodist-pilot-bits-ui/docs-dataattrsvaluecontentmobile.md) | docs | Svelte | 59.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Divider.Content](../rhodist-pilot-spark-web/spark-ui-components-divider-content.md) | @spark-ui/components | React | 80.1 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [PropsTypeContentMobile](../rhodist-pilot-bits-ui/docs-propstypecontentmobile.md) | docs | Svelte | 56.3 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [RatingDisplay.Count](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplay-count.md) | @spark-ui/components | React | 77.5 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [RatingDisplay.Value](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplay-value.md) | @spark-ui/components | React | 79.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [Select.Value](../rhodist-pilot-spark-web/spark-ui-components-select-value.md) | @spark-ui/components | React | 81.7 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [AvatarFallback](../rhodist-pilot-bits-ui/bits-ui-avatarfallback.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only AvatarFallback has room for content. Not found in either: what it is for. |
| [CheckboxGroupLabel](../rhodist-pilot-bits-ui/bits-ui-checkboxgrouplabel.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only CheckboxGroupLabel has room for content. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
