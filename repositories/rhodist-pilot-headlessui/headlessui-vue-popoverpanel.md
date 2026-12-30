---
name: PopoverPanel
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/popover/popover.ts
framework: Vue
written or installed: written
owner: none
score: 79.92
findings:
  - component description
  - edge case coverage
  - few todos
  - input documentation
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - PopoverButton
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# PopoverPanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PopoverPanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PopoverPanel"]{1.0000, 1.0000, 1.0000, 0.0714, 0.8000, 1.0000, 0.5947, 1.0000, 1.0000, 0.2500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, static, unmount, focus, id. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 33 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 679 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 48.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Hidden"] --> c["PopoverPanel"]
  c --> u0["Popover"]
```

**Components built on PopoverPanel**

- [Popover](playground-vue-popover.md)

## Similarity

```mermaid
quadrantChart
    title PopoverPanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PopoverPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverButton · headlessui/vue: [0.84, 0.50]
    TabGroup: [0.59, 0.50]
    FocusSentinel: [0.58, 0.24]
    PopoverButton · headlessui/react: [0.58, 0.45]
    FocusTrap: [0.43, 0.51]
    ToastClose: [0.40, 0.59]
    Button: [0.39, 0.03]
    Dialog: [0.38, 0.43]
```

The most similar is PopoverButton · @headlessui/vue. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PopoverButton · @headlessui/vue](headlessui-vue-popoverbutton.md) | @headlessui/vue | Vue | 79.9 | Both are buttons. Both can be hidden, appear only sometimes and show content, and have a button that can react to focus. | Not found in PopoverButton · @headlessui/vue: what it is made of. |
| [TabGroup](headlessui-react-tabgroup.md) | @headlessui/react | React | 80.0 | Both are buttons. Both can appear only sometimes and show content, and have a button that can react to focus. | Only this one can be hidden, and has room for content. Only TabGroup has a button. |
| [FocusSentinel](headlessui-react-focussentinel.md) | @headlessui/react | React | 64.3 | Both are buttons. Both can appear only sometimes, and have a button that can react to focus. | Only this one can be hidden and show content, and has room for content. Only FocusSentinel has a button. |
| [PopoverButton · @headlessui/react](headlessui-react-popoverbutton.md) | @headlessui/react | React | 77.0 | Both are buttons. Both can appear only sometimes, and have a button that can react to focus. | Only this one can be hidden and show content, and has room for content. Only PopoverButton · @headlessui/react has a button. |
| [FocusTrap](headlessui-react-focustrap.md) | @headlessui/react | React | 80.6 | Both can appear only sometimes, and have a button that can react to focus. | Only this one can be hidden and show content, and has room for content. Only FocusTrap has a button. Not found in FocusTrap: what it is for. |
| [ToastClose](../mui-base-ui/base-ui-react-toastclose.md) | @base-ui/react | React | 85.5 | Both are buttons. Both can be hidden and show content, and have a button that can react to focus. | Only this one can appear only sometimes, and has room for content. Only ToastClose has a button that can be hidden, show content and be pressed. |
| [Button](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-roving-focus-client-button.md) | @repo/ssr-testing | React | 47.7 | Both are buttons. Both can show content, and have a button that can react to focus. | Only this one can be hidden and appear only sometimes, and has room for content. Only Button has a button that can show content and be pressed. |
| [Dialog](headlessui-react-dialog.md) | @headlessui/react | React | 75.7 | Both can appear only sometimes and show content, have a button that can react to focus, and have room for content. | Only this one can be hidden. Only Dialog can appear elsewhere on the page, and has a button. Not found in Dialog: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
