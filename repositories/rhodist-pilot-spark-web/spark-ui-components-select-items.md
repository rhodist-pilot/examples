---
name: Select.Items
repository: rhodist-pilot/spark-web
source: packages/components/src/select/SelectItems.tsx
framework: React
written or installed: written
owner: none
score: 76.43
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - focus management
  - form integration
  - input documentation
  - required input defaults
  - small dependency tree
  - tree shakability
  - typed inputs
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Select.Items

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Select.Items
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Select.Items"]{0.9048, 1.0000, 0.6000, 0.5625, 0.7692, 0.1667, 1.0000, 0.8819, 1.0000, 0.0000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'children', 'className', 'ref', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className, ref. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: children, className, ref. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Select.Items"] --> u0["A11ySelect"]
```

**Components built on Select.Items**

- [A11ySelect](spark-a11yselect.md)

## Similarity

```mermaid
quadrantChart
    title Select.Items
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Select.Items: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectBubbleInput: [0.57, 0.42]
    SelectTrigger · radix-ui/react-select: [0.47, 0.46]
    CalendarMonthSelect: [0.45, 0.31]
    CalendarYearSelect: [0.45, 0.31]
    SelectTrigger · base-ui/react: [0.44, 0.59]
    SelectTrigger · bits-ui: [0.43, 0.30]
    A11ySelect: [0.43, 0.22]
    ComboboxInput: [0.43, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectBubbleInput](../rhodist-pilot-primitives/radix-ui-react-select-selectbubbleinput.md) | @radix-ui/react-select | React | 71.4 | Both are combo boxes. Both have a combo box that can work in a form, be required, be disabled and show content. | Only this one has a combo box that can carry a label. Only SelectBubbleInput has a combo box that can be hidden and take focus, and has an option that can hold a value. Not found in SelectBubbleInput: what it is made of. |
| [SelectTrigger · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selecttrigger.md) | @radix-ui/react-select | React | 73.9 | Both are combo boxes. Both have a combo box that can be required, be disabled, show content and change a value. | Only this one has a combo box that can work in a form and carry a label, and has room for content in a combo box. Only SelectTrigger · @radix-ui/react-select has a combo box that can be pressed, respond to keys and suggest entries. |
| [CalendarMonthSelect](../rhodist-pilot-bits-ui/bits-ui-calendarmonthselect.md) | bits-ui | Svelte | 65.0 | Both are combo boxes. Both have a combo box that can carry a label, show content, change a value and hold a value. | Only this one has a combo box that can work in a form, be required and be disabled. Only CalendarMonthSelect has an option that can hold a value, be selected and show content. |
| [CalendarYearSelect](../rhodist-pilot-bits-ui/bits-ui-calendaryearselect.md) | bits-ui | Svelte | 65.0 | Both are combo boxes. Both have a combo box that can carry a label, show content, change a value and hold a value. | Only this one has a combo box that can work in a form, be required and be disabled. Only CalendarYearSelect has an option that can hold a value, be selected and show content. |
| [SelectTrigger · @base-ui/react](../mui-base-ui/base-ui-react-selecttrigger.md) | @base-ui/react | React | 81.6 | Both are combo boxes. Both have a combo box that can be required, carry a label, show content and change a value. | Only this one has a combo box that can work in a form and be disabled, and has room for content in a combo box. Only SelectTrigger · @base-ui/react has a combo box that can be read-only, open a popup and be pressed. |
| [SelectTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selecttrigger.md) | bits-ui | Svelte | 64.6 | Both are combo boxes. Both have a combo box that can be disabled, show content, change a value and hold a value. | Only this one has a combo box that can work in a form, be required and carry a label. Only SelectTrigger · bits-ui has a combo box that can open a popup, be pressed and track an active item. |
| [A11ySelect](spark-a11yselect.md) | spark | React | 59.7 | Both have a combo box that can work in a form, be required, be disabled and carry a label. | This one is a combo box and A11ySelect is a region. Only this one has room for content in a combo box. Only A11ySelect has an option that can hold a value, be disabled and show content. |
| [ComboboxInput](../rhodist-pilot-headlessui/headlessui-vue-comboboxinput.md) | @headlessui/vue | Vue | 76.1 | Both are combo boxes. Both have a combo box that can be disabled, carry a label, show content and change a value. | Only this one has a combo box that can work in a form and be required, and has room for content in a combo box. Only ComboboxInput has a combo box that can track an active item, react to focus and respond to keys. |
