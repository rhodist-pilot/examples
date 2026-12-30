---
name: PageHeader
repository: rhodist-pilot/naive-ui
source: src/page-header/src/PageHeader.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 68.35
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - simple functions
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# PageHeader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PageHeader
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PageHeader"]{1.0000, 0.9167, 0.2143, 0.0000, 0.5000, 0.8500, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: title, subtitle, extra, onBack. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 100.5 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Complexity.** One function has 22 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: onBack. Add a type to each one. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ArrowBackIcon"] --> c["PageHeader"]
  p1["NBaseIcon"] --> c
```

## Similarity

```mermaid
quadrantChart
    title PageHeader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PageHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    SortButton: [0.55, 0.36]
    Empty: [0.54, 0.48]
    Result: [0.54, 0.49]
    Circle: [0.54, 0.53]
    MenuOptionContent: [0.53, 0.55]
    Step: [0.53, 0.52]
    Line: [0.52, 0.51]
    ToggleButton: [0.52, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SortButton](naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content. Not found in this one: what it is for. |
| [Empty](naive-ui-src-empty-src-empty-empty.md) | naive-ui | Vue | 66.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture, and has an icon in text. Not found in either: what it is for. |
| [Result](naive-ui-result.md) | naive-ui | Vue | 67.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture, and has an icon in text. Not found in either: what it is for. |
| [Circle](naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon in text. Not found in either: what it is for. |
| [MenuOptionContent](naive-ui-menuoptioncontent.md) | naive-ui | Vue | 71.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in either: what it is for. |
| [Step](naive-ui-step.md) | naive-ui | Vue | 69.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in either: what it is for. |
| [Line](naive-ui-line.md) | naive-ui | Vue | 69.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture, and has an icon in text and text. Not found in either: what it is for. |
| [ToggleButton](naive-ui-togglebutton.md) | naive-ui | Vue | 68.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
