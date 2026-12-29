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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: show, showMask, maskClosable, preset, to, displayDirective, transformOrigin, zIndex, autoFocus, trapFocus, closeOnEsc, blockScroll, draggable, onEsc, onUpdate:show, onUpdateShow, onAfterEnter, onBeforeLeave, onAfterLeave, onClose, onPositiveClick, onNegativeClick, onMaskClick, internalDialog, internalModal, internalAppear, overlayStyle, onBeforeHide, onAfterHide, onHide, unstableShowMask. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 174.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 25.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 171.2 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 31 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: preset, to, displayDirective, transformOrigin, draggable, onEsc, onUpdate:show, onUpdateShow, onAfterEnter, onBeforeLeave, onAfterLeave, onClose, onPositiveClick, onNegativeClick, onMaskClick, internalAppear, overlayStyle, onBeforeHide, onAfterHide, onHide. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 37 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 381 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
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
