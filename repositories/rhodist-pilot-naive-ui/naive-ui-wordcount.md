---
name: WordCount
repository: rhodist-pilot/naive-ui
source: src/input/src/WordCount.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 72.44
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# WordCount

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WordCount
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["WordCount"]{1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["WordCount"] --> u0["Input"]
```

**Components built on WordCount**

- [Input](naive-ui-input.md)

## Similarity

```mermaid
quadrantChart
    title WordCount
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WordCount: [0.93, 0.50] radius: 8, color: #1a7f37
    Badge · acme/react: [0.52, 0.16]
    Badge · docs: [0.52, 0.22]
    Badge · fixture/feature-react-wrapper: [0.52, 0.72]
    Blockquote · docs: [0.52, 0.22]
    Blockquote · naive-ui: [0.52, 0.51]
    Chip.Content: [0.52, 0.58]
    Chip.LeadingIcon: [0.52, 0.55]
    Chip.TrailingIcon: [0.52, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Badge · @acme/react](../rhodist-pilot-acme-design-system/acme-react-badge.md) | @acme/react | React | 51.8 | Both have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [Badge · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md) | docs | Svelte | 55.4 | Both have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Badge · @fixture/feature-react-wrapper](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badge.md) | @fixture/feature-react-wrapper | React | 85.8 | Both have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [Blockquote · docs](../rhodist-pilot-bits-ui/docs-blockquote.md) | docs | Svelte | 55.4 | Both have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Blockquote · naive-ui](naive-ui-blockquote.md) | naive-ui | Vue | 73.1 | Both have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Chip.Content](../rhodist-pilot-spark-web/spark-ui-components-chip-content.md) | @spark-ui/components | React | 77.4 | Both have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [Chip.LeadingIcon](../rhodist-pilot-spark-web/spark-ui-components-chip-leadingicon.md) | @spark-ui/components | React | 75.4 | Both have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [Chip.TrailingIcon](../rhodist-pilot-spark-web/spark-ui-components-chip-trailingicon.md) | @spark-ui/components | React | 75.4 | Both have text that can show content, and have room for content in text. | Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
