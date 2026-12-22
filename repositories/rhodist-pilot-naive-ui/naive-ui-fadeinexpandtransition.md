---
name: FadeInExpandTransition
repository: rhodist-pilot/naive-ui
source: src/_internal/fade-in-expand-transition/src/FadeInExpandTransition.ts
framework: Vue
written or installed: written
author: 07akioni
score: 68.7
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# FadeInExpandTransition

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FadeInExpandTransition
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["FadeInExpandTransition"]{1.0000, 0.9357, 0.0714, 0.0000, 0.5000, 0.9625, 1.0000, 0.8750, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: appear, group, mode, onLeave, onAfterLeave, onAfterEnter, width, reverse. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: mode. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["FadeInExpandTransition"] --> u0["Alert"]
  c --> u1["CollapseItemContent"]
  c --> u2["CollapseTransition"]
  c --> u3["MessageEnvironment"]
  c --> u4["MotionWrapper"]
  c --> u5["NButton"]
  c --> u6["NSubmenu"]
  c --> u7["SlotMachine"]
  c --> u8["UploadFileList"]
  c --> u9["UploadProgress"]
  c --> u10["1 more"]
```

**Components built on FadeInExpandTransition**

- [Alert](naive-ui-alert.md)
- [CollapseItemContent](naive-ui-collapseitemcontent.md)
- [CollapseTransition](naive-ui-collapsetransition.md)
- [MessageEnvironment](naive-ui-messageenvironment.md)
- [MotionWrapper](naive-ui-motionwrapper.md)
- [NButton](naive-ui-nbutton.md)
- [NSubmenu](naive-ui-nsubmenu.md)
- [SlotMachine](naive-ui-slotmachine.md)
- [UploadFileList](naive-ui-uploadfilelist.md)
- [UploadProgress](naive-ui-uploadprogress.md)

<details>
<summary>1 more</summary>

- [XButton](naive-ui-xbutton.md)

</details>

## Similarity

```mermaid
quadrantChart
    title FadeInExpandTransition
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FadeInExpandTransition: [0.93, 0.50] radius: 8, color: #1a7f37
    Error: [0.23, 0.39]
    Head: [0.23, 0.38]
    ModeWatcher: [0.22, 0.61]
    ModeWatcherLite: [0.22, 0.60]
    CollapseItemContent: [0.20, 0.51]
    CollapseTransition: [0.20, 0.48]
    SlotMachine: [0.20, 0.53]
    Document: [0.16, 0.34]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Error](../vercel-next-js/next-error.md) | next | React | 62.3 | Both can work in a form and show content. | Only Error can appear only sometimes. Not found in either: what it is for. |
| [Head](../vercel-next-js/next-head.md) | next | React | 61.5 | Both can work in a form and show content. | Only Head can appear only sometimes. Not found in either: what it is for. |
| [ModeWatcher](../svecosystem-mode-watcher/mode-watcher-modewatcher.md) | mode-watcher | Svelte | 75.6 | Both can work in a form. | Only this one can show content. Only ModeWatcher can appear only sometimes. Not found in either: what it is for. |
| [ModeWatcherLite](../svecosystem-mode-watcher/mode-watcher-modewatcherlite.md) | mode-watcher | Svelte | 74.5 | Both can work in a form. | Only this one can show content. Only ModeWatcherLite can appear only sometimes. Not found in either: what it is for. |
| [CollapseItemContent](naive-ui-collapseitemcontent.md) | naive-ui | Vue | 69.5 | Both can work in a form and show content. | Only CollapseItemContent can appear only sometimes. Not found in either: what it is for. |
| [CollapseTransition](naive-ui-collapsetransition.md) | naive-ui | Vue | 67.6 | Both can work in a form and show content. | Only CollapseTransition can appear only sometimes. Not found in either: what it is for. |
| [SlotMachine](naive-ui-slotmachine.md) | naive-ui | Vue | 70.4 | Both can work in a form and show content. | Only SlotMachine can appear only sometimes. Not found in this one: what it is for. |
| [Document](../vercel-next-js/next-document.md) | next | React | 59.3 | Both can work in a form and show content. | Only Document can show an image or media and appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
