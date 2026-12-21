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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, children, refName, focus, anchor, portal, modal, transition, static, unmount, id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 46. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 919 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `popover.tsx:321`: React Hook useCallback has a missing dependency: 'machine.selectors'
  - `popover.tsx:391`: Expected expression to be used
  - `popover.tsx:811`: React Hook useEffect has an unnecessary dependency: internalPanelRef.current.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 106096 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 304.2 KB of code from outside its repository, most of it from @floating-ui/react, @react-aria/interactions, @floating-ui/core. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 15111 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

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
