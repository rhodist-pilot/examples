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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 299640 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 39748 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 803.7 KB of code from outside its repository, most of it from @rc-component/select, @rc-component/form, @rc-component/trigger. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 18. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `index.tsx:97`: React Hook useLayoutEffect has a missing dependency: 'activeColor'
  - `index.tsx:98`: React Hook useLayoutEffect has a complex expression in the dependency array.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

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
    CalendarDay: [0.51, 0.43]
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
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both have a button that can take focus, carry a label, be disabled and be pressed. | Only this one has a button that can respond to keys. Only CalendarDay has room for content in a button. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
