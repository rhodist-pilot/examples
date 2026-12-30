---
name: PopoverPanel
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/components/popover/popover.tsx
framework: React
written or installed: written
owner: none
score: 78.06
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.2.10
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["PopoverPanel"]{1.0000, 1.0000, 0.9000, 0.0714, 0.8000, 0.8572, 0.5333, 1.0000, 1.0000, 0.5455, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, children, refName, focus, anchor, portal, modal, transition, static, unmount, id. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Code Quality

- **Complexity.** One function has 46 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 919 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `popover.tsx:321`: React Hook useCallback has a missing dependency: 'machine.selectors'
  - `popover.tsx:391`: Expected expression to be used
  - `popover.tsx:811`: React Hook useEffect has an unnecessary dependency: internalPanelRef.current.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 106.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 304.2 KB of code from outside its repository, mostly from @floating-ui/react, @react-aria/interactions, @floating-ui/core. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 15.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["CloseProvider"] --> c["PopoverPanel"]
  p1["Hidden"] --> c
  p2["PopoverPanelContext.Provider"] --> c
  p3["Portal"] --> c
  p4["ResetOpenClosedProvider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title PopoverPanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PopoverPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    Dialog: [0.64, 0.46]
    TabGroup: [0.53, 0.53]
    FocusSentinel: [0.52, 0.27]
    FocusTrap: [0.52, 0.54]
    PopoverButton: [0.52, 0.48]
    Example: [0.45, 0.03]
    App · playground-react: [0.44, 0.08]
    App · playground-react: [0.44, 0.08]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Dialog](headlessui-react-dialog.md) | @headlessui/react | React | 75.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus. | Only Dialog has room for content. Not found in either: what it is for. |
| [TabGroup](headlessui-react-tabgroup.md) | @headlessui/react | React | 80.0 | Both can appear only sometimes and show content, and have a button that can react to focus. | Only this one can appear elsewhere on the page. Not found in this one: what it is for. |
| [FocusSentinel](headlessui-react-focussentinel.md) | @headlessui/react | React | 64.3 | Both can appear only sometimes, and have a button that can react to focus. | Only this one can appear elsewhere on the page and show content. Not found in this one: what it is for. |
| [FocusTrap](headlessui-react-focustrap.md) | @headlessui/react | React | 80.6 | Both can appear only sometimes, and have a button that can react to focus. | Only this one can appear elsewhere on the page and show content. Not found in either: what it is for. |
| [PopoverButton](headlessui-react-popoverbutton.md) | @headlessui/react | React | 77.0 | Both can appear only sometimes, and have a button that can react to focus. | Only this one can appear elsewhere on the page and show content. Not found in this one: what it is for. |
| [Example](playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) | playground-react | React | 49.3 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus. | Only Example has a button that can be pressed, and has a heading and text. Not found in either: what it is for. |
| [App · playground-react](playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus. | Only App · playground-react has a button that can show content and be pressed, and has room for content. Not found in either: what it is for. |
| [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus. | Only App · playground-react has a button that can show content and be pressed, and has room for content. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
