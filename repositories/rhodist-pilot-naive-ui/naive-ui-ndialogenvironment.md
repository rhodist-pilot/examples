---
name: NDialogEnvironment
repository: rhodist-pilot/naive-ui
source: src/dialog/src/DialogEnvironment.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 59.63
findings:
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - required input defaults
  - simple functions
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NDialogEnvironment

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NDialogEnvironment
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NDialogEnvironment"]{1.0000, 0.6111, 0.2143, 0.0000, 0.5000, 0.9750, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._
- **Missing required inputs.** Add fallback behavior for the untyped required input 'onInternalAfterLeave', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: internalKey, to, onInternalAfterLeave. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 178704 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 25751 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 171.2 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: to, onInternalAfterLeave. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `DialogEnvironment.tsx:163`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.

### Impact

```mermaid
flowchart LR
  p0["NDialog"] --> c["NDialogEnvironment"]
  p1["NModal"] --> c
  c --> u0["NDialogProvider"]
```

**Components built on NDialogEnvironment**

- [NDialogProvider](naive-ui-ndialogprovider.md)

## Similarity

```mermaid
quadrantChart
    title NDialogEnvironment
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NDialogEnvironment: [0.93, 0.50] radius: 8, color: #1a7f37
    NDialogProvider: [0.73, 0.57]
    NDialog: [0.67, 0.68]
    Modal: [0.57, 0.58]
    NModalEnvironment: [0.57, 0.54]
    NModalProvider: [0.57, 0.46]
    BodyWrapper: [0.55, 0.63]
    Popconfirm: [0.50, 0.55]
    Tabs: [0.50, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NDialogProvider](naive-ui-ndialogprovider.md) | naive-ui | Vue | 63.9 | Both are dialogs. Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | — |
| [NDialog](naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both are dialogs. Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can scroll, react to hover and appear elsewhere on the page. |
| [Modal](naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Not found in Modal: what it is for. |
| [NModalEnvironment](naive-ui-nmodalenvironment.md) | naive-ui | Vue | 62.2 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Not found in NModalEnvironment: what it is for. |
| [NModalProvider](naive-ui-nmodalprovider.md) | naive-ui | Vue | 57.2 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Not found in NModalProvider: what it is for. |
| [BodyWrapper](naive-ui-bodywrapper.md) | naive-ui | Vue | 67.5 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Only this one can appear elsewhere on the page. Not found in BodyWrapper: what it is for. |
| [Popconfirm](naive-ui-popconfirm.md) | naive-ui | Vue | 62.8 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can scroll and react to hover. Not found in Popconfirm: what it is for. |
| [Tabs](naive-ui-tabs.md) | naive-ui | Vue | 57.1 | Both can scroll, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can appear elsewhere on the page, and has a button in a dialog. Not found in Tabs: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
