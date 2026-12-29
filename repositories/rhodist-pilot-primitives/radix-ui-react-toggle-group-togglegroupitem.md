---
name: ToggleGroupItem
repository: rhodist-pilot/primitives
source: packages/react/toggle-group/src/toggle-group.tsx
framework: React
written or installed: written
owner: none
score: 76.35
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ToggleGroupItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToggleGroupItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ToggleGroupItem"]{1.0000, 1.0000, 0.8000, 0.2143, 0.7400, 0.7143, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeToggleGroup. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RovingFocusGroup.Item"] --> c["ToggleGroupItem"]
  p1["Toggle"] --> c
  p2["ToggleGroupItemImpl"] --> c
  c --> u0["ToolbarToggleItem"]
```

**Components built on ToggleGroupItem**

- [ToolbarToggleItem](radix-ui-react-toolbar-toolbartoggleitem.md)

## Similarity

```mermaid
quadrantChart
    title ToggleGroupItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToggleGroupItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ToolbarToggleItem: [0.74, 0.43]
    ToolbarButton: [0.58, 0.50]
    RovingFocusGroupItem: [0.43, 0.32]
    CollapsePanel: [0.33, 0.41]
    ToolbarLink: [0.32, 0.50]
    Toggle: [0.30, 0.61]
    ToggleGroup.Toggle: [0.30, 0.60]
    ComboboxPopup: [0.29, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToolbarToggleItem](radix-ui-react-toolbar-toolbartoggleitem.md) | @radix-ui/react-toolbar | React | 72.4 | Both have a button that can stay pressed, and have text that can react to focus, respond to keys and take focus. | Not found in this one: what it is for. |
| [ToolbarButton](radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 76.3 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has a button that can stay pressed. Not found in this one: what it is for. |
| [RovingFocusGroupItem](radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has a button that can stay pressed, show content and be pressed. Only RovingFocusGroupItem has room for content in text. Not found in either: what it is for. |
| [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) | @rc-component/collapse | React | 70.7 | Both have text that can respond to keys, take focus, be pressed and show content. | Only this one has a button that can stay pressed, and has text that can react to focus. Only CollapsePanel has room for content. Not found in either: what it is for. |
| [ToolbarLink](radix-ui-react-toolbar-toolbarlink.md) | @radix-ui/react-toolbar | React | 76.3 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has a button that can stay pressed, show content and be pressed. Only ToolbarLink has a link that can respond to keys, show content and go somewhere. Not found in this one: what it is for. |
| [Toggle](../mui-base-ui/base-ui-react-toggle.md) | @base-ui/react | React | 82.7 | Both can appear only sometimes, and have a button that can stay pressed, show content and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. Not found in this one: what it is for. |
| [ToggleGroup.Toggle](../rhodist-pilot-spark-web/spark-ui-components-togglegroup-toggle.md) | @spark-ui/components | React | 82.0 | Both can appear only sometimes, and have a button that can stay pressed, show content and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. Not found in this one: what it is for. |
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 70.2 | Both can react to focus, and have text that can take focus, be pressed and show content. | Only this one has a button that can stay pressed and be pressed, and has text that can respond to keys. Only ComboboxPopup has text that can carry a label. Not found in either: what it is for. |
