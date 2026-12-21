---
name: PopoverContent
repository: rhodist-pilot/primitives
source: packages/react/popover/src/popover.tsx
framework: React
written or installed: written
owner: none
score: 77.34
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - few todos
  - focus management
  - input defaults
  - input documentation
  - null tolerance
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.3.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# PopoverContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PopoverContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PopoverContent"]{0.9048, 1.0000, 0.8333, 0.2857, 0.7692, 0.5000, 0.9292, 1.0000, 0.2500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopePopover. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 133.1 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, tslib. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Code Quality

- **File size.** The component is 495 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `popover.tsx:510`: Using a spread operator here creates a new object unnecessarily.

### Impact

```mermaid
flowchart LR
  p0["DismissableLayer"] --> c["PopoverContent"]
  p1["FocusScope"] --> c
  p2["FocusScopeBranchProvider"] --> c
  p3["PopoverContentImpl"] --> c
  p4["PopoverContentModal"] --> c
  p5["PopoverContentNonModal"] --> c
  p6["PopperPrimitive.Content"] --> c
  p7["Presence"] --> c
  p8["RemoveScroll"] --> c
```

## Similarity

```mermaid
quadrantChart
    title PopoverContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PopoverContent: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogContent: [0.36, 0.52]
    DialogContent: [0.32, 0.51]
    SliderThumb: [0.26, 0.32]
    Command: [0.24, 0.43]
    SelectContent: [0.24, 0.45]
    Calendar: [0.21, 0.36]
    RangeCalendar: [0.21, 0.37]
    CollapsePanel: [0.20, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogContent](radix-ui-react-alert-dialog-alertdialogcontent.md) | @radix-ui/react-alert-dialog | React | 78.4 | Both can respond to keys, take focus and appear only sometimes, and have a dialog that can show content. | Not found in this one: what it is for. |
| [DialogContent](radix-ui-react-dialog-dialogcontent.md) | @radix-ui/react-dialog | React | 77.9 | Both can respond to keys, take focus and appear only sometimes, and have a dialog that can show content. | Not found in either: what it is for. |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can respond to keys, take focus and appear only sometimes, and have room for content. | Only this one has a dialog that can show content. Only SliderThumb has room for content in text. Not found in either: what it is for. |
| [Command](../rhodist-pilot-bits-ui/bits-ui-command.md) | bits-ui | Svelte | 73.1 | Both can respond to keys, take focus and appear only sometimes, and have room for content. | Only this one has a dialog that can show content. Only Command has room for content in an application, text in an application and room for content in text. Not found in this one: what it is for. |
| [SelectContent](radix-ui-react-select-selectcontent.md) | @radix-ui/react-select | React | 74.5 | Both can respond to keys, take focus and appear only sometimes, and have room for content. | Only SelectContent can appear elsewhere on the page. Not found in this one: what it is for. |
| [Calendar](../rhodist-pilot-bits-ui/bits-ui-calendar.md) | bits-ui | Svelte | 69.0 | Both can respond to keys, appear only sometimes and show content, and have room for content. | Only this one can take focus. Not found in either: what it is for. |
| [RangeCalendar](../rhodist-pilot-bits-ui/bits-ui-rangecalendar.md) | bits-ui | Svelte | 69.5 | Both can respond to keys, appear only sometimes and show content, and have room for content. | Only this one can take focus. Not found in either: what it is for. |
| [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) | @rc-component/collapse | React | 70.7 | Both can respond to keys, take focus and appear only sometimes, and have room for content. | Only CollapsePanel has text that can be pressed. Not found in either: what it is for. |
