---
name: Empty
repository: rhodist-pilot/naive-ui
source: src/empty/src/Empty.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 66.94
findings:
  - boolean input hygiene
  - component description
  - composed content
  - edge case coverage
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
rhodist version: source-253f0ffe9790
---

# Empty

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Empty
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Empty"]{1.0000, 0.6667, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.8000, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: description, showDescription, showIcon, size, renderIcon. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 115.2 KB of code from outside its repository, mostly from lodash-es, seemly, date-fns. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 26.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 6.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: showDescription / showIcon. Combine them into a single input that lists the options. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: size, renderIcon. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NBaseIcon"] --> c["Empty"]
  c --> u0["Body"]
  c --> u1["CascaderMenu"]
  c --> u2["SelectMenu"]
  c --> u3["ThemeEditor"]
  c --> u4["TransferList · naive-ui"]
  c --> u5["TransferList · naive-ui"]
  c --> u6["Tree"]
```

**Components built on Empty**

- [Body](naive-ui-body.md)
- [CascaderMenu](naive-ui-cascadermenu.md)
- [SelectMenu](naive-ui-selectmenu.md)
- [ThemeEditor](naive-ui-themeeditor.md)
- [TransferList · naive-ui](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md)
- [TransferList · naive-ui](naive-ui-src-transfer-src-transferlist-transferlist.md)
- [Tree](naive-ui-tree.md)

## Similarity

```mermaid
quadrantChart
    title Empty
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Empty: [0.93, 0.50] radius: 8, color: #1a7f37
    Result: [0.72, 0.51]
    Icon: [0.67, 0.49]
    Circle: [0.64, 0.55]
    Close: [0.63, 0.61]
    Clear: [0.62, 0.54]
    Line: [0.62, 0.53]
    Notification: [0.60, 0.41]
    NotificationEnvironment: [0.59, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Result](naive-ui-result.md) | naive-ui | Vue | 67.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in either: what it is for. |
| [Icon](naive-ui-icon.md) | naive-ui | Vue | 66.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear only sometimes, and has room for content. Not found in either: what it is for. |
| [Circle](naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content in text. Only Circle has an icon that can draw a picture. Not found in either: what it is for. |
| [Close](naive-ui-close.md) | naive-ui | Vue | 73.5 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear only sometimes, and has room for content in text and room for content. Not found in either: what it is for. |
| [Clear](naive-ui-clear.md) | naive-ui | Vue | 69.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in either: what it is for. |
| [Line](naive-ui-line.md) | naive-ui | Vue | 69.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content in text and text. Not found in either: what it is for. |
| [Notification](naive-ui-notification.md) | naive-ui | Vue | 61.7 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only Notification can react to hover. Not found in either: what it is for. |
| [NotificationEnvironment](naive-ui-notificationenvironment.md) | naive-ui | Vue | 59.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only NotificationEnvironment can react to hover. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
