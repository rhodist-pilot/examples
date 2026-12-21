---
name: NotificationProvider
repository: rhodist-pilot/naive-ui
source: src/notification/src/NotificationProvider.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 67.04
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NotificationProvider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NotificationProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NotificationProvider"]{1.0000, 0.6429, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.7143, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: containerClass, containerStyle, to, scrollable, max, placement, keepAliveOnHover. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 89161 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 14136 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 149.2 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: containerStyle, to, placement. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `NotificationProvider.tsx:9`: Identifier 'Fragment' is imported but never used.

### Impact

```mermaid
flowchart LR
  p0["NotificationContainer"] --> c["NotificationProvider"]
  p1["NotificationEnvironment"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NotificationProvider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NotificationProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    BackTop: [0.47, 0.50]
    Body: [0.45, 0.39]
    MainTable: [0.45, 0.57]
    Notification: [0.44, 0.41]
    Card: [0.44, 0.51]
    NotificationEnvironment: [0.44, 0.37]
    FloatButton: [0.43, 0.45]
    SelectionMenu: [0.43, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BackTop](naive-ui-backtop.md) | naive-ui | Vue | 67.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll and react to hover. Not found in this one: what it is for. Not found in BackTop: what it is for and what it is made of. |
| [Body](naive-ui-body.md) | naive-ui | Vue | 60.4 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [MainTable](naive-ui-maintable.md) | naive-ui | Vue | 71.5 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [Notification](naive-ui-notification.md) | naive-ui | Vue | 61.7 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll and appear elsewhere on the page. Not found in either: what it is for. |
| [Card](naive-ui-card.md) | naive-ui | Vue | 67.3 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [NotificationEnvironment](naive-ui-notificationenvironment.md) | naive-ui | Vue | 59.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll and appear elsewhere on the page. Not found in either: what it is for. |
| [FloatButton](naive-ui-floatbutton.md) | naive-ui | Vue | 64.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll and appear elsewhere on the page, and has room for content in text. Not found in this one: what it is for. |
| [SelectionMenu](naive-ui-selectionmenu.md) | naive-ui | Vue | 70.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll. Only SelectionMenu has an icon that can draw a picture. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
