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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, children, refName, initialFocus, initialFocusFallback, features, containers. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: initialFocus (ref), initialFocusFallback (ref). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 42401 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 6.3 KB of code from outside its repository, most of it from use-sync-external-store. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 15. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 348 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
