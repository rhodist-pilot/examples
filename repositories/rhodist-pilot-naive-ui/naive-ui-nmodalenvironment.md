---
name: NModalEnvironment
repository: rhodist-pilot/naive-ui
source: src/modal/src/ModalEnvironment.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 62.21
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NModalEnvironment

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NModalEnvironment
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NModalEnvironment"]{1.0000, 0.8000, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: onInternalAfterLeave. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: internalKey, onInternalAfterLeave. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 176.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 25.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 171.2 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: onInternalAfterLeave. Add a type to each one. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NModal"] --> c["NModalEnvironment"]
  c --> u0["NModalProvider"]
```

**Components built on NModalEnvironment**

- [NModalProvider](naive-ui-nmodalprovider.md)

## Similarity

```mermaid
quadrantChart
    title NModalEnvironment
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NModalEnvironment: [0.93, 0.50] radius: 8, color: #1a7f37
    Modal: [0.57, 0.54]
    NModalProvider: [0.57, 0.42]
    NDialogEnvironment: [0.57, 0.46]
    NDialogProvider: [0.57, 0.53]
    BodyWrapper: [0.56, 0.59]
    NDialog: [0.52, 0.63]
    Popconfirm: [0.51, 0.51]
    Tabs: [0.50, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Modal](naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Not found in either: what it is for. |
| [NModalProvider](naive-ui-nmodalprovider.md) | naive-ui | Vue | 57.2 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Not found in either: what it is for. |
| [NDialogEnvironment](naive-ui-ndialogenvironment.md) | naive-ui | Vue | 59.6 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Not found in this one: what it is for. |
| [NDialogProvider](naive-ui-ndialogprovider.md) | naive-ui | Vue | 63.9 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Not found in this one: what it is for. |
| [BodyWrapper](naive-ui-bodywrapper.md) | naive-ui | Vue | 67.5 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [NDialog](naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can scroll, react to hover and appear elsewhere on the page. Not found in this one: what it is for. |
| [Popconfirm](naive-ui-popconfirm.md) | naive-ui | Vue | 62.8 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can scroll and react to hover. Not found in either: what it is for. |
| [Tabs](naive-ui-tabs.md) | naive-ui | Vue | 57.1 | Both can scroll, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can appear elsewhere on the page, and has a button in a dialog. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
