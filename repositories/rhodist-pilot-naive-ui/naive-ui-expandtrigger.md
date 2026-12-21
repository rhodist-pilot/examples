---
name: ExpandTrigger
repository: rhodist-pilot/naive-ui
source: src/data-table/src/TableParts/ExpandTrigger.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 63.83
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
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

# ExpandTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ExpandTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ExpandTrigger"]{1.0000, 0.7083, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.4445, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, expanded, loading, onClick, renderExpandIcon, rowData. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'onClick', 'rowData', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 20.4 KB of code from outside its repository, most of it from css-render, @css-render/plugin-bem, @emotion/hash. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: onClick, renderExpandIcon, rowData. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ChevronRightIcon"] --> c["ExpandTrigger"]
  p1["NBaseIcon"] --> c
  p2["NBaseLoading"] --> c
  p3["NIconSwitchTransition"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ExpandTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ExpandTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    TreeNodeSwitcher: [0.62, 0.54]
    Suffix: [0.56, 0.59]
    SortButton: [0.53, 0.44]
    MenuOptionContent: [0.51, 0.63]
    Step: [0.51, 0.60]
    Empty: [0.50, 0.55]
    Result: [0.50, 0.56]
    Circle: [0.50, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TreeNodeSwitcher](naive-ui-treenodeswitcher.md) | naive-ui | Vue | 66.5 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in this one: what it is for. |
| [Suffix](naive-ui-suffix.md) | naive-ui | Vue | 69.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only Suffix has room for content in text. Not found in this one: what it is for. |
| [SortButton](naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an image that can carry a label, and has an icon in an image and room for content in an image. Not found in this one: what it is for. |
| [MenuOptionContent](naive-ui-menuoptioncontent.md) | naive-ui | Vue | 71.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an image that can carry a label, and has an icon in an image and room for content in an image. Not found in either: what it is for. |
| [Step](naive-ui-step.md) | naive-ui | Vue | 69.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an image that can carry a label, and has an icon in an image. Not found in either: what it is for. |
| [Empty](naive-ui-src-empty-src-empty-empty.md) | naive-ui | Vue | 66.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an image that can carry a label, and has an icon in an image and an icon in text. Only Empty has room for content in text. Not found in either: what it is for. |
| [Result](naive-ui-result.md) | naive-ui | Vue | 67.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an image that can carry a label, and has an icon in an image and an icon in text. Only Result has room for content in text. Not found in either: what it is for. |
| [Circle](naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an image that can carry a label, and has an icon in an image and an icon in text. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
