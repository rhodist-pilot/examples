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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopePopover. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 133.1 KB of code from outside its repository, mostly from @floating-ui/core, @floating-ui/dom, tslib. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### Code Quality

- **File size.** The component is 495 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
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
