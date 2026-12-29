---
name: NDialogProvider
repository: rhodist-pilot/naive-ui
source: src/dialog/src/DialogProvider.ts
framework: Vue
written or installed: written
author: 07akioni
score: 63.87
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - few todos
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
rhodist version: source-104857db1256
---

# NDialogProvider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NDialogProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NDialogProvider"]{1.0000, 0.5000, 0.2143, 0.0000, 0.5000, 0.9833, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: injectionKey, to. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: to. Add a type to each one. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 181.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 26.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 171.2 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["NDialogEnvironment"] --> c["NDialogProvider"]
```

## Similarity

```mermaid
quadrantChart
    title NDialogProvider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NDialogProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    NDialogEnvironment: [0.73, 0.43]
    NDialog: [0.67, 0.60]
    Modal: [0.57, 0.51]
    NModalEnvironment: [0.57, 0.47]
    NModalProvider: [0.57, 0.39]
    BodyWrapper: [0.55, 0.56]
    Popconfirm: [0.50, 0.48]
    Tabs: [0.50, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NDialogEnvironment](naive-ui-ndialogenvironment.md) | naive-ui | Vue | 59.6 | Both are dialogs. Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | — |
| [NDialog](naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both are dialogs. Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can scroll, react to hover and appear elsewhere on the page. |
| [Modal](naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Not found in Modal: what it is for. |
| [NModalEnvironment](naive-ui-nmodalenvironment.md) | naive-ui | Vue | 62.2 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Not found in NModalEnvironment: what it is for. |
| [NModalProvider](naive-ui-nmodalprovider.md) | naive-ui | Vue | 57.2 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Not found in NModalProvider: what it is for. |
| [BodyWrapper](naive-ui-bodywrapper.md) | naive-ui | Vue | 67.5 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Only this one can appear elsewhere on the page. Not found in BodyWrapper: what it is for. |
| [Popconfirm](naive-ui-popconfirm.md) | naive-ui | Vue | 62.8 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can scroll and react to hover. Not found in Popconfirm: what it is for. |
| [Tabs](naive-ui-tabs.md) | naive-ui | Vue | 57.1 | Both can scroll, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can appear elsewhere on the page, and has a button in a dialog. Not found in Tabs: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
