---
name: Body
repository: rhodist-pilot/naive-ui
source: src/data-table/src/TableParts/Body.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 60.37
findings:
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - simple functions
  - small files
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Body

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Body
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Body"]{1.0000, 0.8095, 0.2143, 0.0000, 0.5000, 0.5667, 1.0000, 0.3750, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: onResize, showHeader, flexHeight, bodyStyle. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 332.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 46.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 315.8 KB of code from outside its repository, mostly from lodash-es, vueuc, treemate. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 104 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1133 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Body.tsx:19`: Identifier 'Fragment' is imported but never used.

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: onResize, bodyStyle. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NEmpty"] --> c["Body"]
  p1["NScrollbar"] --> c
  p2["TableHeader"] --> c
  p3["VirtualList"] --> c
  c --> u0["MainTable"]
```

**Components built on Body**

- [MainTable](naive-ui-maintable.md)

## Similarity

```mermaid
quadrantChart
    title Body
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Body: [0.93, 0.50] radius: 8, color: #1a7f37
    MainTable: [0.55, 0.69]
    Card: [0.47, 0.62]
    NotificationProvider: [0.45, 0.61]
    LayoutSider: [0.43, 0.67]
    Message: [0.43, 0.48]
    NotificationEnvironment: [0.42, 0.48]
    Notification: [0.41, 0.52]
    Tag: [0.40, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MainTable](naive-ui-maintable.md) | naive-ui | Vue | 71.5 | Both can scroll, have a table that can react to hover, have a row group that can show content, and have text that can be disabled. | Not found in either: what it is for. |
| [Card](naive-ui-card.md) | naive-ui | Vue | 67.3 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Not found in either: what it is for. |
| [NotificationProvider](naive-ui-notificationprovider.md) | naive-ui | Vue | 67.0 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only NotificationProvider can appear elsewhere on the page. Not found in either: what it is for. |
| [LayoutSider](naive-ui-layoutsider.md) | naive-ui | Vue | 70.6 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one has room for content. Only LayoutSider has an icon that can draw a picture. Not found in this one: what it is for. |
| [Message](naive-ui-message.md) | naive-ui | Vue | 58.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has a row group in a table and a row in a row group. Not found in either: what it is for. |
| [NotificationEnvironment](naive-ui-notificationenvironment.md) | naive-ui | Vue | 59.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has a row group that can show content. Not found in either: what it is for. |
| [Notification](naive-ui-notification.md) | naive-ui | Vue | 61.7 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, has a row group that can show content, and has a row group in a table. Not found in either: what it is for. |
| [Tag](naive-ui-tag.md) | naive-ui | Vue | 67.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, has a row group that can show content, and has a row group in a table. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
