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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 73.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 148.5 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._
- **Missing accessibility details.** Some elements leave out details their role or grouping requires, so screen readers can't describe them fully. Add what each role requires, and give each group a label of its own. _Effort: small._

#### Code Quality

- **Complexity.** One function has 29 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 366 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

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
