---
name: Card
repository: rhodist-pilot/naive-ui
source: src/card/src/Card.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 67.34
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - required annotations
  - semantic elements
  - simple functions
  - small files
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Card

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Card
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Card"]{0.5556, 1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 0.7442, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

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
- **Bundle size.** The raw bundle is 73804 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 148.5 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11162 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._
- **Required annotations.** Declare what each role requires alongside it, and give an element that groups its children a label of its own in place of theirs. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 29. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 366 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["NBaseClose"] --> c["Card"]
  p1["NScrollbar"] --> c
  c --> u0["BodyWrapper"]
```

**Components built on Card**

- [BodyWrapper](naive-ui-bodywrapper.md)

## Similarity

```mermaid
quadrantChart
    title Card
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Card: [0.93, 0.50] radius: 8, color: #1a7f37
    Body: [0.47, 0.38]
    MainTable: [0.46, 0.57]
    NotificationProvider: [0.44, 0.50]
    Message: [0.44, 0.36]
    LayoutSider: [0.44, 0.55]
    BackTop: [0.42, 0.49]
    DrawerContent: [0.42, 0.51]
    FloatButton: [0.42, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Body](naive-ui-body.md) | naive-ui | Vue | 60.4 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Not found in either: what it is for. |
| [MainTable](naive-ui-maintable.md) | naive-ui | Vue | 71.5 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Not found in either: what it is for. |
| [NotificationProvider](naive-ui-notificationprovider.md) | naive-ui | Vue | 67.0 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only NotificationProvider can appear elsewhere on the page. Not found in either: what it is for. |
| [Message](naive-ui-message.md) | naive-ui | Vue | 58.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll. Not found in either: what it is for. |
| [LayoutSider](naive-ui-layoutsider.md) | naive-ui | Vue | 70.6 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one has a heading and room for content. Only LayoutSider has an icon that can draw a picture. Not found in this one: what it is for. |
| [BackTop](naive-ui-backtop.md) | naive-ui | Vue | 67.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll and react to hover. Only BackTop can appear elsewhere on the page. Not found in this one: what it is for. Not found in BackTop: what it is for and what it is made of. |
| [DrawerContent](naive-ui-drawercontent.md) | naive-ui | Vue | 68.2 | Both can scroll, have a heading that can show content, and have text that can be disabled and carry a label. | Only DrawerContent has a heading that can carry a level. Not found in either: what it is for. |
| [FloatButton](naive-ui-floatbutton.md) | naive-ui | Vue | 64.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has a heading that can show content. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
