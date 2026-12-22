---
name: TabGroup
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/components/tabs/tabs.tsx
framework: React
written or installed: written
owner: none
score: 80
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - FocusSentinel
  - PopoverButton
component version: 2.2.10
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TabGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TabGroup"]{1.0000, 0.9524, 0.0714, 0.8000, 0.8572, 0.7942, 1.0000, 1.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, children, refName, defaultIndex, onChange, selectedIndex, vertical, manual. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **File size.** The component is 576 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 19. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `tabs.tsx:299`: React Hook useMemo has missing dependencies: 'change', 'registerTab', and 'registerPanel'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 55.3 KB of code from outside its repository, most of it from @react-aria/interactions, @react-aria/utils, @react-aria/focus. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 40825 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FocusSentinel"] --> c["TabGroup"]
  p1["StableCollection"] --> c
  p2["TabsActionsContext.Provider"] --> c
  p3["TabsDataContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TabGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    FocusSentinel: [0.80, 0.24]
    PopoverButton · headlessui/react: [0.80, 0.45]
    PopoverButton · headlessui/vue: [0.71, 0.50]
    FocusTrap: [0.64, 0.51]
    PopoverPanel · headlessui/vue: [0.59, 0.50]
    Button: [0.55, 0.03]
    PopoverPanel · headlessui/react: [0.53, 0.47]
    Dialog: [0.50, 0.43]
```

The most similar is FocusSentinel. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FocusSentinel](headlessui-react-focussentinel.md) | @headlessui/react | React | 64.3 | Both are buttons. Both can appear only sometimes, and have a button that can react to focus. | Only this one can show content. |
| [PopoverButton · @headlessui/react](headlessui-react-popoverbutton.md) | @headlessui/react | React | 77.0 | Both are buttons. Both can appear only sometimes, and have a button that can react to focus. | Only this one can show content. |
| [PopoverButton · @headlessui/vue](headlessui-vue-popoverbutton.md) | @headlessui/vue | Vue | 79.9 | Both are buttons. Both can appear only sometimes and show content, and have a button that can react to focus. | Only PopoverButton · @headlessui/vue can be hidden. Not found in PopoverButton · @headlessui/vue: what it is made of. |
| [FocusTrap](headlessui-react-focustrap.md) | @headlessui/react | React | 80.6 | Both can appear only sometimes, and have a button that can react to focus. | Only this one can show content. Not found in FocusTrap: what it is for. |
| [PopoverPanel · @headlessui/vue](headlessui-vue-popoverpanel.md) | @headlessui/vue | Vue | 79.9 | Both are buttons. Both can appear only sometimes and show content, and have a button that can react to focus. | Only this one has a button. Only PopoverPanel · @headlessui/vue can be hidden, and has room for content. |
| [Button](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-roving-focus-client-button.md) | @repo/ssr-testing | React | 47.7 | Both are buttons. Both can show content, and have a button that can react to focus. | Only this one can appear only sometimes. Only Button has a button that can show content and be pressed. |
| [PopoverPanel · @headlessui/react](headlessui-react-popoverpanel.md) | @headlessui/react | React | 78.1 | Both can appear only sometimes and show content, and have a button that can react to focus. | Only PopoverPanel · @headlessui/react can appear elsewhere on the page. Not found in PopoverPanel · @headlessui/react: what it is for. |
| [Dialog](headlessui-react-dialog.md) | @headlessui/react | React | 75.7 | Both can appear only sometimes and show content, and have a button that can react to focus. | Only Dialog can appear elsewhere on the page, and has room for content. Not found in Dialog: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
