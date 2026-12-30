---
name: PanelPicker
repository: rhodist-pilot/ant-design
source: components/color-picker/components/PanelPicker/index.tsx
framework: React
written or installed: written
owner: none
score: 66.57
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - simple functions
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# PanelPicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PanelPicker
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PanelPicker"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.5000, 0.9000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 299.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 39.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 803.7 KB of code from outside its repository, mostly from @rc-component/select, @rc-component/form, @rc-component/trigger. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `index.tsx:97`: React Hook useLayoutEffect has a missing dependency: 'activeColor'
  - `index.tsx:98`: React Hook useLayoutEffect has a complex expression in the dependency array.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ColorClear"] --> c["PanelPicker"]
  p1["ColorInput"] --> c
  p2["GradientColorBar"] --> c
  p3["RcColorPicker"] --> c
  p4["Segmented"] --> c
  c --> u0["ColorPickerPanel"]
```

**Components built on PanelPicker**

- [ColorPickerPanel](antd-colorpickerpanel.md)

## Similarity

```mermaid
quadrantChart
    title PanelPicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PanelPicker: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorPicker: [0.64, 0.75]
    ColorTrigger: [0.64, 0.44]
    SelectDemoCustomValue: [0.64, 0.38]
    ColorClear: [0.61, 0.46]
    ColorPickerPanel: [0.58, 0.53]
    DialogClose: [0.53, 0.50]
    ToolbarButton: [0.53, 0.58]
    CalendarDay: [0.51, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorPicker](antd-colorpicker.md) | antd | React | 81.6 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Only ColorPicker has room for content in text. Not found in either: what it is for. |
| [ColorTrigger](antd-colortrigger.md) | antd | React | 63.1 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Only this one has room for content. Not found in either: what it is for. |
| [SelectDemoCustomValue](../rhodist-pilot-bits-ui/docs-selectdemocustomvalue.md) | docs | Svelte | 59.5 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Only this one has room for content. Not found in either: what it is for. |
| [ColorClear](antd-colorclear.md) | antd | React | 64.2 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Only this one can appear only sometimes and show content, and has room for content. Not found in this one: what it is for. |
| [ColorPickerPanel](antd-colorpickerpanel.md) | antd | React | 68.6 | Both have a button that can respond to keys, take focus, carry a label and be disabled. | Only ColorPickerPanel has text in a separator and room for content in text. Not found in either: what it is for. |
| [DialogClose](../rhodist-pilot-bits-ui/bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both have a button that can respond to keys, take focus, be disabled and be pressed. | Only this one has a button that can carry a label. Only DialogClose has room for content in a button. Not found in this one: what it is for. |
| [ToolbarButton](../rhodist-pilot-bits-ui/bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both have a button that can respond to keys, take focus, be disabled and be pressed. | Only this one has a button that can carry a label. Only ToolbarButton has room for content in a button. Not found in this one: what it is for. |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 64.8 | Both have a button that can take focus, carry a label, be disabled and be pressed. | Only this one has a button that can respond to keys. Only CalendarDay has room for content in a button. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
