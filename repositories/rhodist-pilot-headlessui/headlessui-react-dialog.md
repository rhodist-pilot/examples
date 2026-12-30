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
rhodist version: source-253f0ffe9790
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, children, refName, open, onClose, initialFocus, role, autoFocus, transition, \_\_demoMode. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: initialFocus (ref). Rename them to match. _Effort: large._

#### Code Quality

- **Complexity.** One function has 26 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 475 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 103.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 14.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 6.3 KB of code from outside its repository, mostly from use-sync-external-store. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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
