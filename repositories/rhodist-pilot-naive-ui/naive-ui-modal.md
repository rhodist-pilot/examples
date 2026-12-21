---
name: Modal
repository: rhodist-pilot/naive-ui
source: src/modal/src/Modal.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 64.37
findings:
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - simple functions
  - small files
  - style overrides
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Modal

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Modal
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Modal"]{1.0000, 1.0000, 0.6411, 0.2143, 0.0000, 0.5000, 0.7108, 1.0000, 0.4355, 0.3750, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: show, showMask, maskClosable, preset, to, displayDirective, transformOrigin, zIndex, autoFocus, trapFocus, closeOnEsc, blockScroll, draggable, onEsc, onUpdate:show, onUpdateShow, onAfterEnter, onBeforeLeave, onAfterLeave, onClose, onPositiveClick, onNegativeClick, onMaskClick, internalDialog, internalModal, internalAppear, overlayStyle, onBeforeHide, onAfterHide, onHide, unstableShowMask. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 174504 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 25353 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 171.2 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 31 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: preset, to, displayDirective, transformOrigin, draggable, onEsc, onUpdate:show, onUpdateShow, onAfterEnter, onBeforeLeave, onAfterLeave, onClose, onPositiveClick, onNegativeClick, onMaskClick, internalAppear, overlayStyle, onBeforeHide, onAfterHide, onHide. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 37. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 381 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Modal.tsx:360`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.

### Impact

```mermaid
flowchart LR
  p0["NModalBodyWrapper"] --> c["Modal"]
  p1["VLazyTeleport"] --> c
  c --> u0["NDialogEnvironment"]
  c --> u1["NModalEnvironment"]
```

**Components built on Modal**

- [NDialogEnvironment](naive-ui-ndialogenvironment.md)
- [NModalEnvironment](naive-ui-nmodalenvironment.md)

## Similarity

```mermaid
quadrantChart
    title Modal
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Modal: [0.93, 0.50] radius: 8, color: #1a7f37
    NModalEnvironment: [0.57, 0.46]
    NModalProvider: [0.57, 0.38]
    NDialogEnvironment: [0.57, 0.42]
    NDialogProvider: [0.57, 0.49]
    BodyWrapper: [0.56, 0.55]
    NDialog: [0.52, 0.60]
    Popconfirm: [0.51, 0.47]
    Tabs: [0.50, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NModalEnvironment](naive-ui-nmodalenvironment.md) | naive-ui | Vue | 62.2 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Not found in either: what it is for. |
| [NModalProvider](naive-ui-nmodalprovider.md) | naive-ui | Vue | 57.2 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Not found in either: what it is for. |
| [NDialogEnvironment](naive-ui-ndialogenvironment.md) | naive-ui | Vue | 59.6 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Not found in this one: what it is for. |
| [NDialogProvider](naive-ui-ndialogprovider.md) | naive-ui | Vue | 63.9 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Not found in this one: what it is for. |
| [BodyWrapper](naive-ui-bodywrapper.md) | naive-ui | Vue | 67.5 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [NDialog](naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can scroll, react to hover and appear elsewhere on the page. Not found in this one: what it is for. |
| [Popconfirm](naive-ui-popconfirm.md) | naive-ui | Vue | 62.8 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can scroll and react to hover. Not found in either: what it is for. |
| [Tabs](naive-ui-tabs.md) | naive-ui | Vue | 57.1 | Both can scroll, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can appear elsewhere on the page, and has a button in a dialog. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
