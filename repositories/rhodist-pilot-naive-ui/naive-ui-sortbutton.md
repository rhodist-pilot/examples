---
name: SortButton
repository: rhodist-pilot/naive-ui
source: src/data-table/src/HeaderButton/SortButton.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 60.11
findings:
  - component description
  - composed content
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

# SortButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SortButton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SortButton"]{1.0000, 0.5000, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: column. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: column. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: column. Add a type to each one. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 84.1 KB of code from outside its repository, mostly from lodash-es, css-render, @css-render/plugin-bem. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ArrowDownIcon"] --> c["SortButton"]
  p1["NBaseIcon"] --> c
  p2["RenderSorter"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SortButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SortButton: [0.93, 0.50] radius: 8, color: #1a7f37
    TreeNodeSwitcher: [0.72, 0.61]
    MenuOptionContent: [0.59, 0.69]
    Step: [0.58, 0.66]
    Empty: [0.58, 0.61]
    Result: [0.58, 0.63]
    Circle: [0.58, 0.67]
    Close: [0.57, 0.72]
    ToggleButton: [0.57, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TreeNodeSwitcher](naive-ui-treenodeswitcher.md) | naive-ui | Vue | 66.5 | Both are text. Both have text that can be disabled, carry a label, be pressed and be hidden. | Only TreeNodeSwitcher has an image that can carry a label, and has an image in text and an icon in an image. |
| [MenuOptionContent](naive-ui-menuoptioncontent.md) | naive-ui | Vue | 71.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in MenuOptionContent: what it is for. |
| [Step](naive-ui-step.md) | naive-ui | Vue | 69.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in Step: what it is for. |
| [Empty](naive-ui-src-empty-src-empty-empty.md) | naive-ui | Vue | 66.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture, and has an icon in text. Only Empty has room for content in text and room for content. Not found in Empty: what it is for. |
| [Result](naive-ui-result.md) | naive-ui | Vue | 67.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture, and has an icon in text. Only Result has room for content in text and room for content. Not found in Result: what it is for. |
| [Circle](naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon in text. Only Circle has room for content. Not found in Circle: what it is for. |
| [Close](naive-ui-close.md) | naive-ui | Vue | 73.5 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear only sometimes, and has an icon in text. Not found in Close: what it is for. |
| [ToggleButton](naive-ui-togglebutton.md) | naive-ui | Vue | 68.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear only sometimes. Not found in ToggleButton: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
