---
name: DrawerContent
repository: rhodist-pilot/naive-ui
source: src/drawer/src/DrawerContent.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 68.16
findings:
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DrawerContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DrawerContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["DrawerContent"]{0.8000, 1.0000, 0.7583, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.5833, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: title, headerClass, headerStyle, footerClass, footerStyle, bodyClass, bodyStyle, bodyContentClass, bodyContentStyle, nativeScrollbar, scrollbarProps, closable. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 58.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 148.5 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 9.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: headerStyle, footerStyle, bodyStyle, bodyContentStyle, scrollbarProps. Add a type to each one. _Effort: medium._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NBaseClose"] --> c["DrawerContent"]
  p1["NScrollbar"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DrawerContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DrawerContent: [0.93, 0.50] radius: 8, color: #1a7f37
    Card: [0.42, 0.49]
    Body: [0.37, 0.37]
    MainTable: [0.37, 0.56]
    NotificationProvider: [0.35, 0.48]
    LayoutSider: [0.35, 0.54]
    Message: [0.34, 0.35]
    SelectionMenu: [0.33, 0.54]
    BackTop: [0.33, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Card](naive-ui-card.md) | naive-ui | Vue | 67.3 | Both can scroll, have a heading that can show content, and have text that can be disabled and carry a label. | Only this one has a heading that can carry a level. Not found in either: what it is for. |
| [Body](naive-ui-body.md) | naive-ui | Vue | 60.4 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one has a heading that can carry a level. Not found in either: what it is for. |
| [MainTable](naive-ui-maintable.md) | naive-ui | Vue | 71.5 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one has a heading that can carry a level. Not found in either: what it is for. |
| [NotificationProvider](naive-ui-notificationprovider.md) | naive-ui | Vue | 67.0 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one has a heading that can carry a level. Only NotificationProvider can appear elsewhere on the page. Not found in either: what it is for. |
| [LayoutSider](naive-ui-layoutsider.md) | naive-ui | Vue | 70.6 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one has a heading that can carry a level, and has text. Only LayoutSider has an icon that can draw a picture. Not found in this one: what it is for. |
| [Message](naive-ui-message.md) | naive-ui | Vue | 58.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, has a heading that can carry a level, and has room for content in a heading. Not found in either: what it is for. |
| [SelectionMenu](naive-ui-selectionmenu.md) | naive-ui | Vue | 70.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has a heading that can carry a level. Only SelectionMenu can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |
| [BackTop](naive-ui-backtop.md) | naive-ui | Vue | 67.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll and react to hover, and has a heading that can carry a level. Only BackTop can appear elsewhere on the page. Not found in this one: what it is for. Not found in BackTop: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
