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
rhodist version: source-42e1f44fabbe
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

- **Missing required inputs.** Add fallback behavior for the untyped required input 'colors', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: colors, clsPrefix. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: colors. _Effort: medium._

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
