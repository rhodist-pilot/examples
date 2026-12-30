---
name: FocusTrap
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/components/focus-trap/focus-trap.tsx
framework: React
written or installed: written
owner: none
score: 80.58
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.2.10
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# FocusTrap

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FocusTrap
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["FocusTrap"]{1.0000, 1.0000, 0.7222, 0.0714, 0.8000, 0.8572, 0.9075, 1.0000, 0.5714, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, children, refName, initialFocus, initialFocusFallback, features, containers. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: initialFocus (ref), initialFocusFallback (ref). Rename them to match. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 42.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 6.3 KB of code from outside its repository, mostly from use-sync-external-store. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 348 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Hidden"] --> c["FocusTrap"]
  c --> u0["Dialog"]
```

**Components built on FocusTrap**

- [Dialog](headlessui-react-dialog.md)

## Similarity

```mermaid
quadrantChart
    title FocusTrap
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FocusTrap: [0.93, 0.50] radius: 8, color: #1a7f37
    FocusSentinel: [0.65, 0.23]
    PopoverButton · headlessui/react: [0.65, 0.44]
    TabGroup: [0.64, 0.49]
    PopoverPanel · headlessui/react: [0.52, 0.46]
    PopoverButton · headlessui/vue: [0.51, 0.49]
    Dialog: [0.49, 0.42]
    PopoverPanel · headlessui/vue: [0.43, 0.49]
    Button: [0.39, 0.03]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FocusSentinel](headlessui-react-focussentinel.md) | @headlessui/react | React | 64.3 | Both can appear only sometimes, and have a button that can react to focus. | Not found in this one: what it is for. |
| [PopoverButton · @headlessui/react](headlessui-react-popoverbutton.md) | @headlessui/react | React | 77.0 | Both can appear only sometimes, and have a button that can react to focus. | Not found in this one: what it is for. |
| [TabGroup](headlessui-react-tabgroup.md) | @headlessui/react | React | 80.0 | Both can appear only sometimes, and have a button that can react to focus. | Only TabGroup can show content. Not found in this one: what it is for. |
| [PopoverPanel · @headlessui/react](headlessui-react-popoverpanel.md) | @headlessui/react | React | 78.1 | Both can appear only sometimes, and have a button that can react to focus. | Only PopoverPanel · @headlessui/react can appear elsewhere on the page and show content. Not found in either: what it is for. |
| [PopoverButton · @headlessui/vue](headlessui-vue-popoverbutton.md) | @headlessui/vue | Vue | 79.9 | Both can appear only sometimes, and have a button that can react to focus. | Only PopoverButton · @headlessui/vue can be hidden and show content. Not found in this one: what it is for. Not found in PopoverButton · @headlessui/vue: what it is made of. |
| [Dialog](headlessui-react-dialog.md) | @headlessui/react | React | 75.7 | Both can appear only sometimes, and have a button that can react to focus. | Only Dialog can appear elsewhere on the page and show content, and has room for content. Not found in either: what it is for. |
| [PopoverPanel · @headlessui/vue](headlessui-vue-popoverpanel.md) | @headlessui/vue | Vue | 79.9 | Both can appear only sometimes, and have a button that can react to focus. | Only this one has a button. Only PopoverPanel · @headlessui/vue can be hidden and show content, and has room for content. Not found in this one: what it is for. |
| [Button](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-roving-focus-client-button.md) | @repo/ssr-testing | React | 47.7 | Both have a button that can react to focus. | Only this one can appear only sometimes. Only Button has a button that can show content and be pressed. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
