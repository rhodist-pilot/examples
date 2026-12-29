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
rhodist version: source-104857db1256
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

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: children, className, ref. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, className, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: children, className, ref. Add a type to each one. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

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
    SelectTrigger · radix-ui/react-select: [0.47, 0.48]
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
| [SelectTrigger · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selecttrigger.md) | @radix-ui/react-select | React | 75.0 | Both are combo boxes. Both have a combo box that can be required, be disabled, show content and change a value. | Only this one has a combo box that can work in a form and carry a label, and has room for content in a combo box. Only SelectTrigger · @radix-ui/react-select has a combo box that can be pressed, respond to keys and suggest entries. |
| [CalendarMonthSelect](../rhodist-pilot-bits-ui/bits-ui-calendarmonthselect.md) | bits-ui | Svelte | 65.0 | Both are combo boxes. Both have a combo box that can carry a label, show content, change a value and hold a value. | Only this one has a combo box that can work in a form, be required and be disabled. Only CalendarMonthSelect has an option that can hold a value, be selected and show content. |
| [CalendarYearSelect](../rhodist-pilot-bits-ui/bits-ui-calendaryearselect.md) | bits-ui | Svelte | 65.0 | Both are combo boxes. Both have a combo box that can carry a label, show content, change a value and hold a value. | Only this one has a combo box that can work in a form, be required and be disabled. Only CalendarYearSelect has an option that can hold a value, be selected and show content. |
| [SelectTrigger · @base-ui/react](../mui-base-ui/base-ui-react-selecttrigger.md) | @base-ui/react | React | 81.6 | Both are combo boxes. Both have a combo box that can be required, carry a label, show content and change a value. | Only this one has a combo box that can work in a form and be disabled, and has room for content in a combo box. Only SelectTrigger · @base-ui/react has a combo box that can be read-only, open a popup and be pressed. |
| [SelectTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selecttrigger.md) | bits-ui | Svelte | 64.6 | Both are combo boxes. Both have a combo box that can be disabled, show content, change a value and hold a value. | Only this one has a combo box that can work in a form, be required and carry a label. Only SelectTrigger · bits-ui has a combo box that can open a popup, be pressed and track an active item. |
| [A11ySelect](spark-a11yselect.md) | spark | React | 59.7 | Both have a combo box that can work in a form, be required, be disabled and carry a label. | This one is a combo box and A11ySelect is a region. Only this one has room for content in a combo box. Only A11ySelect has an option that can hold a value, be disabled and show content. |
| [ComboboxInput](../rhodist-pilot-headlessui/headlessui-vue-comboboxinput.md) | @headlessui/vue | Vue | 76.1 | Both are combo boxes. Both have a combo box that can be disabled, carry a label, show content and change a value. | Only this one has a combo box that can work in a form and be required, and has room for content in a combo box. Only ComboboxInput has a combo box that can track an active item, react to focus and respond to keys. |
