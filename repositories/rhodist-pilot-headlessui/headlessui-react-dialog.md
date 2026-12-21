---
name: Dialog
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/components/dialog/dialog.tsx
framework: React
written or installed: written
owner: none
score: 75.7
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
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
rhodist version: source-42e1f44fabbe
---

# Dialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dialog
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Dialog"]{1.0000, 0.7240, 0.0714, 0.8000, 0.8572, 0.7514, 1.0000, 1.0000, 0.4444, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, children, refName, open, onClose, initialFocus, role, autoFocus, transition, \_\_demoMode. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: initialFocus (ref). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 26. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 475 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 103025 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 14728 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 6.3 KB of code from outside its repository, most of it from use-sync-external-store. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CloseProvider"] --> c["Dialog"]
  p1["DialogContext.Provider"] --> c
  p2["FocusTrap"] --> c
  p3["ForcePortalRoot"] --> c
  p4["InternalDialog"] --> c
  p5["MainTreeProvider"] --> c
  p6["Portal"] --> c
  p7["PortalGroup"] --> c
  p8["ResetOpenClosedProvider"] --> c
  p9["Transition"] --> c
  c --> u0["App · playground-react"]
  c --> u1["App · playground-react"]
  c --> u2["App · playground-react"]
  c --> u3["App · playground-react"]
  c --> u4["DialogFocusIssue"]
  c --> u5["Example"]
  c --> u6["Home · playground-react"]
  c --> u7["Home · playground-react"]
  c --> u8["Home · playground-react"]
```

**Components built on Dialog**

- [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md)
- [App · playground-react](playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md)
- [App · playground-react](playground-react-playgrounds-react-page-examples-dialog-dialog-scroll-issue-app.md)
- [App · playground-react](playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md)
- [DialogFocusIssue](playground-react-dialogfocusissue.md)
- [Example](playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md)
- [Home · playground-react](playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md)
- [Home · playground-react](playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md)
- [Home · playground-react](playground-react-playgrounds-react-page-examples-dialog-dialog-home.md)

## Similarity

```mermaid
quadrantChart
    title Dialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dialog: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverPanel: [0.64, 0.54]
    TabGroup: [0.50, 0.57]
    FocusSentinel: [0.49, 0.31]
    FocusTrap: [0.49, 0.58]
    PopoverButton: [0.49, 0.52]
    App · playground-react: [0.48, 0.12]
    App · playground-react: [0.48, 0.12]
    App · playground-react: [0.48, 0.13]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PopoverPanel](headlessui-react-popoverpanel.md) | @headlessui/react | React | 78.1 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus. | Only this one has room for content. Not found in either: what it is for. |
| [TabGroup](headlessui-react-tabgroup.md) | @headlessui/react | React | 80.0 | Both can appear only sometimes and show content, and have a button that can react to focus. | Only this one can appear elsewhere on the page, and has room for content. Not found in this one: what it is for. |
| [FocusSentinel](headlessui-react-focussentinel.md) | @headlessui/react | React | 64.3 | Both can appear only sometimes, and have a button that can react to focus. | Only this one can appear elsewhere on the page and show content, and has room for content. Not found in this one: what it is for. |
| [FocusTrap](headlessui-react-focustrap.md) | @headlessui/react | React | 80.6 | Both can appear only sometimes, and have a button that can react to focus. | Only this one can appear elsewhere on the page and show content, and has room for content. Not found in either: what it is for. |
| [PopoverButton](headlessui-react-popoverbutton.md) | @headlessui/react | React | 77.0 | Both can appear only sometimes, and have a button that can react to focus. | Only this one can appear elsewhere on the page and show content, and has room for content. Not found in this one: what it is for. |
| [App · playground-react](playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus. | Only App · playground-react has a button that can show content and be pressed. Not found in either: what it is for. |
| [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus. | Only App · playground-react has a button that can show content and be pressed. Not found in either: what it is for. |
| [App · playground-react](playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) | playground-react | React | 53.5 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus. | Only App · playground-react has a button that can show content and be pressed. Not found in either: what it is for. |
