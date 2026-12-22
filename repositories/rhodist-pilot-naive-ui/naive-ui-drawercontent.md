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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, headerClass, headerStyle, footerClass, footerStyle, bodyClass, bodyStyle, bodyContentClass, bodyContentStyle, nativeScrollbar, scrollbarProps, closable. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 58495 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 148.5 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 9089 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: headerStyle, footerStyle, bodyStyle, bodyContentStyle, scrollbarProps. _Effort: medium._
- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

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
