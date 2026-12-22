---
name: BodyWrapper
repository: rhodist-pilot/naive-ui
source: src/modal/src/BodyWrapper.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 67.46
findings:
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - focus management
  - input defaults
  - input documentation
  - null tolerance
  - required input defaults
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
rhodist version: source-28849daf2d67
---

# BodyWrapper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BodyWrapper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BodyWrapper"]{0.9608, 1.0000, 0.7833, 0.2143, 0.0000, 0.5000, 0.8858, 1.0000, 0.5833, 0.3750, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: show, preset, displayDirective, trapFocus, autoFocus, blockScroll, draggable, maskHidden, onClickoutside, onBeforeLeave, onAfterLeave, onPositiveClick, onNegativeClick, onClose, onAfterEnter, onEsc. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 160491 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 23532 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 161.7 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'displayDirective', 'onClickoutside', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input count.** The component takes 16 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: preset, displayDirective, draggable, onClickoutside, onAfterEnter, onEsc. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 17. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 396 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 4 errors. This does not affect the score. _Effort: medium._
  - `BodyWrapper.tsx:197`: Expected expression to be used
  - `BodyWrapper.tsx:198`: Expected expression to be used
  - `BodyWrapper.tsx:259`: Expected to return a value in render function.
  - `BodyWrapper.tsx:322`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NCard"] --> c["BodyWrapper"]
  p1["NDialog"] --> c
  p2["NScrollbar"] --> c
  p3["VFocusTrap"] --> c
  c --> u0["Modal"]
```

**Components built on BodyWrapper**

- [Modal](naive-ui-modal.md)

## Similarity

```mermaid
quadrantChart
    title BodyWrapper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BodyWrapper: [0.93, 0.50] radius: 8, color: #1a7f37
    Modal: [0.56, 0.45]
    NModalEnvironment: [0.56, 0.41]
    NModalProvider: [0.56, 0.33]
    NDialogEnvironment: [0.55, 0.37]
    NDialogProvider: [0.55, 0.44]
    NDialog: [0.53, 0.55]
    Tabs: [0.52, 0.33]
    PopconfirmPanel: [0.50, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Modal](naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Only Modal can appear elsewhere on the page. Not found in either: what it is for. |
| [NModalEnvironment](naive-ui-nmodalenvironment.md) | naive-ui | Vue | 62.2 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Only NModalEnvironment can appear elsewhere on the page. Not found in either: what it is for. |
| [NModalProvider](naive-ui-nmodalprovider.md) | naive-ui | Vue | 57.2 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Only NModalProvider can appear elsewhere on the page. Not found in either: what it is for. |
| [NDialogEnvironment](naive-ui-ndialogenvironment.md) | naive-ui | Vue | 59.6 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Only NDialogEnvironment can appear elsewhere on the page. Not found in this one: what it is for. |
| [NDialogProvider](naive-ui-ndialogprovider.md) | naive-ui | Vue | 63.9 | Both have a dialog that can show content, have a button that can react to focus and respond to keys, and have a heading that can show content. | Only NDialogProvider can appear elsewhere on the page. Not found in this one: what it is for. |
| [NDialog](naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can scroll and react to hover. Not found in this one: what it is for. |
| [Tabs](naive-ui-tabs.md) | naive-ui | Vue | 57.1 | Both can scroll, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a button in a dialog and room for content in a dialog. Not found in either: what it is for. |
| [PopconfirmPanel](naive-ui-popconfirmpanel.md) | naive-ui | Vue | 61.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can scroll and react to hover. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
