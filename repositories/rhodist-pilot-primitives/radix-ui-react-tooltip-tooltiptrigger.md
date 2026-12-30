---
name: TooltipTrigger
repository: rhodist-pilot/primitives
source: packages/react/tooltip/src/tooltip.tsx
framework: React
written or installed: written
owner: none
score: 73.65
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
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.4.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TooltipTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TooltipTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TooltipTrigger"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7692, 0.5000, 0.8658, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeTooltip, aria-describedby. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **File size.** The component is 633 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `tooltip.tsx:588`: Using a spread operator here creates a new object unnecessarily.

### Impact

```mermaid
flowchart LR
  p0["PopperPrimitive.Anchor"] --> c["TooltipTrigger"]
  p1["Primitive.button"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TooltipTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TooltipTrigger · radix-ui/react-tooltip: [0.93, 0.50] radius: 8, color: #1a7f37
    TooltipTrigger · bits-ui: [0.67, 0.46]
    Button: [0.54, 0.07]
    RangeCalendarDay: [0.51, 0.35]
    ToastClose: [0.49, 0.70]
    TabGroup: [0.43, 0.61]
    ToastAction: [0.43, 0.70]
    FocusSentinel: [0.42, 0.34]
    PopoverButton: [0.42, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TooltipTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tooltiptrigger.md) | bits-ui | Svelte | 71.4 | Both are buttons. Both have a button that can carry a description, react to hover, react to focus and show content. | Only TooltipTrigger · bits-ui has a button that can take focus and be disabled, and has room for content in a button. |
| [Button](repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-roving-focus-client-button.md) | @repo/ssr-testing | React | 47.7 | Both are buttons. Both have a button that can react to focus, show content and be pressed. | Only this one can appear only sometimes, and has a button that can carry a description and react to hover. |
| [RangeCalendarDay](../rhodist-pilot-bits-ui/bits-ui-rangecalendarday.md) | bits-ui | Svelte | 64.8 | Both are buttons. Both have a button that can react to hover, react to focus, show content and be pressed. | Only this one has a button that can carry a description. Only RangeCalendarDay has a button that can take focus, carry a label and be disabled. |
| [ToastClose](../mui-base-ui/base-ui-react-toastclose.md) | @base-ui/react | React | 85.5 | Both are buttons. Both have a button that can react to focus, show content and be pressed. | Only this one can appear only sometimes, and has a button that can carry a description and react to hover. Only ToastClose has a button that can be hidden. |
| [TabGroup](../rhodist-pilot-headlessui/headlessui-react-tabgroup.md) | @headlessui/react | React | 80.0 | Both are buttons. Both can appear only sometimes and show content, and have a button that can react to focus. | Only this one has a button that can carry a description, react to hover and show content. |
| [ToastAction](../mui-base-ui/base-ui-react-toastaction.md) | @base-ui/react | React | 85.5 | Both are buttons. Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a button that can carry a description, react to hover and react to focus. |
| [FocusSentinel](../rhodist-pilot-headlessui/headlessui-react-focussentinel.md) | @headlessui/react | React | 64.3 | Both are buttons. Both can appear only sometimes, and have a button that can react to focus. | Only this one has a button that can carry a description, react to hover and show content. |
| [PopoverButton](../rhodist-pilot-headlessui/headlessui-react-popoverbutton.md) | @headlessui/react | React | 77.0 | Both are buttons. Both can appear only sometimes, and have a button that can react to focus. | Only this one has a button that can carry a description, react to hover and show content. |
