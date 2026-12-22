---
name: UploadTrigger
repository: rhodist-pilot/naive-ui
source: src/upload/src/UploadTrigger.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 69.69
findings:
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - simple functions
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# UploadTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title UploadTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["UploadTrigger"]{1.0000, 1.0000, 0.2143, 0.0000, 0.5000, 0.9625, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: abstract. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 20.2 KB of code from outside its repository, most of it from css-render, @css-render/plugin-bem, @emotion/hash. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AddIcon"] --> c["UploadTrigger"]
  p1["NBaseIcon"] --> c
  p2["NUploadDragger"] --> c
  c --> u0["Upload"]
  c --> u1["UploadFileList"]
```

**Components built on UploadTrigger**

- [Upload](naive-ui-upload.md)
- [UploadFileList](naive-ui-uploadfilelist.md)

## Similarity

```mermaid
quadrantChart
    title UploadTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    UploadTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    SortButton: [0.48, 0.34]
    Empty: [0.47, 0.45]
    Result: [0.47, 0.47]
    MenuOptionContent: [0.47, 0.53]
    Circle: [0.47, 0.51]
    Step: [0.46, 0.50]
    PageHeader: [0.46, 0.48]
    ToggleButton: [0.46, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SortButton](naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can take drag and drop, and has room for content. Not found in this one: what it is for. |
| [Empty](naive-ui-src-empty-src-empty-empty.md) | naive-ui | Vue | 66.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can take drag and drop, has an icon that can draw a picture, and has an icon in text. Not found in either: what it is for. |
| [Result](naive-ui-result.md) | naive-ui | Vue | 67.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can take drag and drop, has an icon that can draw a picture, and has an icon in text. Not found in either: what it is for. |
| [MenuOptionContent](naive-ui-menuoptioncontent.md) | naive-ui | Vue | 71.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can take drag and drop. Not found in either: what it is for. |
| [Circle](naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can take drag and drop, and has an icon in text. Not found in either: what it is for. |
| [Step](naive-ui-step.md) | naive-ui | Vue | 69.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can take drag and drop. Not found in either: what it is for. |
| [PageHeader](naive-ui-pageheader.md) | naive-ui | Vue | 68.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can take drag and drop. Not found in either: what it is for. |
| [ToggleButton](naive-ui-togglebutton.md) | naive-ui | Vue | 68.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can take drag and drop and appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
