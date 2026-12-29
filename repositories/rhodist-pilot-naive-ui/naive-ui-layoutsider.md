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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 74.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 140.2 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 23 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 367 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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
