---
name: LayoutSider
repository: rhodist-pilot/naive-ui
source: src/layout/src/LayoutSider.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 70.58
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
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

# LayoutSider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LayoutSider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["LayoutSider"]{1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 0.8189, 1.0000, 1.0000, 1.0000, 1.0000}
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
- **Bundle size.** The raw bundle is 74105 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 140.2 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11027 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 23. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 367 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NScrollbar"] --> c["LayoutSider"]
  p1["ToggleBar"] --> c
  p2["ToggleButton"] --> c
```

## Similarity

```mermaid
quadrantChart
    title LayoutSider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LayoutSider: [0.93, 0.50] radius: 8, color: #1a7f37
    FloatButton: [0.44, 0.40]
    Card: [0.44, 0.45]
    Body: [0.43, 0.33]
    MainTable: [0.43, 0.51]
    NotificationEnvironment: [0.43, 0.31]
    Tab: [0.43, 0.43]
    Notification: [0.42, 0.35]
    SelectOption: [0.42, 0.35]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FloatButton](naive-ui-floatbutton.md) | naive-ui | Vue | 64.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | This one is a complementary and FloatButton is a button. Only this one can scroll, and has room for content in a complementary and an icon in text. |
| [Card](naive-ui-card.md) | naive-ui | Vue | 67.3 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one has an icon that can draw a picture. Only Card has a heading and room for content. Not found in Card: what it is for. |
| [Body](naive-ui-body.md) | naive-ui | Vue | 60.4 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one has an icon that can draw a picture. Only Body has room for content. Not found in Body: what it is for. |
| [MainTable](naive-ui-maintable.md) | naive-ui | Vue | 71.5 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one has an icon that can draw a picture. Only MainTable has a row group and room for content. Not found in MainTable: what it is for. |
| [NotificationEnvironment](naive-ui-notificationenvironment.md) | naive-ui | Vue | 59.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has an icon that can draw a picture. Not found in NotificationEnvironment: what it is for. |
| [Tab](naive-ui-tab.md) | naive-ui | Vue | 66.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has room for content in a complementary. Not found in Tab: what it is for. |
| [Notification](naive-ui-notification.md) | naive-ui | Vue | 61.7 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has room for content in a complementary and an icon in text. Not found in Notification: what it is for. |
| [SelectOption](naive-ui-selectoption.md) | naive-ui | Vue | 61.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has room for content in a complementary. Not found in SelectOption: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
