---
name: ToolbarToggleItem
repository: rhodist-pilot/primitives
source: packages/react/toolbar/src/toolbar.tsx
framework: React
written or installed: written
owner: none
score: 72.42
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ToolbarToggleItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToolbarToggleItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ToolbarToggleItem"]{1.0000, 0.8000, 0.0714, 0.7000, 0.7143, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeToolbar. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ToggleGroupPrimitive.Item"] --> c["ToolbarToggleItem"]
  p1["ToolbarButton"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ToolbarToggleItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToolbarToggleItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ToggleGroupItem: [0.74, 0.57]
    ToolbarButton: [0.74, 0.55]
    Toggle · base-ui/react: [0.45, 0.67]
    ToggleGroup.Toggle: [0.45, 0.66]
    Toggle · radix-ui/react-toggle: [0.44, 0.72]
    RovingFocusGroupItem: [0.43, 0.39]
    VueSwitch: [0.43, 0.61]
    Toggle · bits-ui: [0.41, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToggleGroupItem](radix-ui-react-toggle-group-togglegroupitem.md) | @radix-ui/react-toggle-group | React | 76.3 | Both have a button that can stay pressed, and have text that can react to focus, respond to keys and take focus. | Not found in ToggleGroupItem: what it is for. |
| [ToolbarButton](radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 75.5 | Both are buttons. Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has a button that can stay pressed. |
| [Toggle · @base-ui/react](../mui-base-ui/base-ui-react-toggle.md) | @base-ui/react | React | 82.7 | Both are buttons. Both can appear only sometimes, and have a button that can stay pressed, show content and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. |
| [ToggleGroup.Toggle](../rhodist-pilot-spark-web/spark-ui-components-togglegroup-toggle.md) | @spark-ui/components | React | 82.0 | Both are buttons. Both can appear only sometimes, and have a button that can stay pressed, show content and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. |
| [Toggle · @radix-ui/react-toggle](radix-ui-react-toggle-toggle.md) | @radix-ui/react-toggle | React | 85.4 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. |
| [RovingFocusGroupItem](radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has a button that can stay pressed, show content and be pressed. Only RovingFocusGroupItem has room for content in text. Not found in RovingFocusGroupItem: what it is for. |
| [VueSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-vueswitch.md) | @fixture/feature-stated-role | Vue | 79.2 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. Only VueSwitch has room for content in a button. |
| [Toggle · bits-ui](../rhodist-pilot-bits-ui/bits-ui-toggle.md) | bits-ui | Svelte | 72.7 | Both are buttons. Both can appear only sometimes, and have a button that can stay pressed, show content and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. Only Toggle · bits-ui has a button that can be disabled, and has room for content in a button and room for content. |
