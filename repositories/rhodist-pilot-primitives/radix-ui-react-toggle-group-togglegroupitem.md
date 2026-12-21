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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeToggleGroup. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
    ToolbarButton: [0.58, 0.49]
    RovingFocusGroupItem: [0.43, 0.32]
    CollapsePanel: [0.33, 0.41]
    ToolbarLink: [0.32, 0.49]
    Toggle: [0.30, 0.61]
    ToggleGroup.Toggle: [0.30, 0.60]
    ComboboxPopup: [0.29, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToolbarToggleItem](radix-ui-react-toolbar-toolbartoggleitem.md) | @radix-ui/react-toolbar | React | 72.4 | Both have a button that can stay pressed, and have text that can react to focus, respond to keys and take focus. | Not found in this one: what it is for. |
| [ToolbarButton](radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 75.5 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has a button that can stay pressed. Not found in this one: what it is for. |
| [RovingFocusGroupItem](radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has a button that can stay pressed, show content and be pressed. Only RovingFocusGroupItem has room for content in text. Not found in either: what it is for. |
| [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) | @rc-component/collapse | React | 70.7 | Both have text that can respond to keys, take focus, be pressed and show content. | Only this one has a button that can stay pressed, and has text that can react to focus. Only CollapsePanel has room for content. Not found in either: what it is for. |
| [ToolbarLink](radix-ui-react-toolbar-toolbarlink.md) | @radix-ui/react-toolbar | React | 75.5 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has a button that can stay pressed, show content and be pressed. Only ToolbarLink has a link that can respond to keys, show content and go somewhere. Not found in this one: what it is for. |
| [Toggle](../mui-base-ui/base-ui-react-toggle.md) | @base-ui/react | React | 82.7 | Both can appear only sometimes, and have a button that can stay pressed, show content and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. Not found in this one: what it is for. |
| [ToggleGroup.Toggle](../rhodist-pilot-spark-web/spark-ui-components-togglegroup-toggle.md) | @spark-ui/components | React | 82.0 | Both can appear only sometimes, and have a button that can stay pressed, show content and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. Not found in this one: what it is for. |
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 69.2 | Both can react to focus, and have text that can take focus, be pressed and show content. | Only this one has a button that can stay pressed and be pressed, and has text that can respond to keys. Only ComboboxPopup has text that can carry a label. Not found in either: what it is for. |
