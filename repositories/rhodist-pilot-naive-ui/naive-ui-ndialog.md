---
name: NDialog
repository: rhodist-pilot/naive-ui
source: src/dialog/src/Dialog.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 70.16
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - semantic elements
  - simple functions
  - small files
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NDialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NDialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NDialog"]{0.6667, 1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 0.8214, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 91776 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 14957 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 112.0 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 24. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 313 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NBaseClose"] --> c["NDialog"]
  p1["NBaseIcon"] --> c
  p2["NButton"] --> c
  c --> u0["BodyWrapper"]
  c --> u1["NDialogEnvironment"]
```

**Components built on NDialog**

- [BodyWrapper](naive-ui-bodywrapper.md)
- [NDialogEnvironment](naive-ui-ndialogenvironment.md)

## Similarity

```mermaid
quadrantChart
    title NDialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    NDialogEnvironment: [0.67, 0.32]
    NDialogProvider: [0.67, 0.40]
    PopconfirmPanel: [0.61, 0.35]
    TabsButton: [0.60, 0.44]
    Popconfirm: [0.59, 0.38]
    Calendar: [0.58, 0.42]
    BodyWrapper: [0.53, 0.45]
    Modal: [0.52, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NDialogEnvironment](naive-ui-ndialogenvironment.md) | naive-ui | Vue | 59.6 | Both are dialogs. Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only NDialogEnvironment can scroll, react to hover and appear elsewhere on the page. |
| [NDialogProvider](naive-ui-ndialogprovider.md) | naive-ui | Vue | 63.9 | Both are dialogs. Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only NDialogProvider can scroll, react to hover and appear elsewhere on the page. |
| [PopconfirmPanel](naive-ui-popconfirmpanel.md) | naive-ui | Vue | 61.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has text in a dialog, a button in a dialog and room for content in a dialog. Only PopconfirmPanel has a button, text and room for content. Not found in PopconfirmPanel: what it is for. |
| [TabsButton](naive-ui-tabsbutton.md) | naive-ui | Vue | 66.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | This one is a dialog and TabsButton is a button. Only this one has text in a dialog, a button in a dialog and room for content in a dialog. Only TabsButton has an icon in text. |
| [Popconfirm](naive-ui-popconfirm.md) | naive-ui | Vue | 62.8 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has text in a dialog, a button in a dialog and room for content in a dialog. Only Popconfirm can appear elsewhere on the page, and has a button and text. Not found in Popconfirm: what it is for. |
| [Calendar](naive-ui-calendar.md) | naive-ui | Vue | 65.1 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only Calendar has a button in a group, a group and an icon in text. Not found in Calendar: what it is for. |
| [BodyWrapper](naive-ui-bodywrapper.md) | naive-ui | Vue | 67.5 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only BodyWrapper can scroll and react to hover. Not found in BodyWrapper: what it is for. |
| [Modal](naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only Modal can scroll, react to hover and appear elsewhere on the page. Not found in Modal: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
