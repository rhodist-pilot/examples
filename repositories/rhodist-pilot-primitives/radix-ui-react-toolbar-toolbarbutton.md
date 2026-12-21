---
name: ToolbarButton
repository: rhodist-pilot/primitives
source: packages/react/toolbar/src/toolbar.tsx
framework: React
written or installed: written
owner: none
score: 75.48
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

# ToolbarButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToolbarButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ToolbarButton"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7000, 0.7143, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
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
  p0["Primitive.button"] --> c["ToolbarButton"]
  p1["RovingFocusGroup.Item"] --> c
  c --> u0["ToolbarToggleItem"]
```

**Components built on ToolbarButton**

- [ToolbarToggleItem](radix-ui-react-toolbar-toolbartoggleitem.md)

## Similarity

```mermaid
quadrantChart
    title ToolbarButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToolbarButton: [0.93, 0.50] radius: 8, color: #1a7f37
    ToolbarToggleItem: [0.74, 0.45]
    ToggleGroupItem: [0.58, 0.51]
    RovingFocusGroupItem: [0.55, 0.34]
    CollapsePanel: [0.41, 0.42]
    Chip.ClearButton: [0.40, 0.62]
    IconButtonNestedSlottable: [0.39, 0.03]
    ToolbarLink: [0.38, 0.50]
    TooltipTriggerDetachTest: [0.35, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToolbarToggleItem](radix-ui-react-toolbar-toolbartoggleitem.md) | @radix-ui/react-toolbar | React | 72.4 | Both are buttons. Both have text that can react to focus, respond to keys, take focus and be pressed. | Only ToolbarToggleItem has a button that can stay pressed. |
| [ToggleGroupItem](radix-ui-react-toggle-group-togglegroupitem.md) | @radix-ui/react-toggle-group | React | 76.3 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only ToggleGroupItem has a button that can stay pressed. Not found in ToggleGroupItem: what it is for. |
| [RovingFocusGroupItem](radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has a button that can show content and be pressed, and has a button in text. Only RovingFocusGroupItem has room for content in text. Not found in RovingFocusGroupItem: what it is for. |
| [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) | @rc-component/collapse | React | 70.7 | Both have text that can respond to keys, take focus, be pressed and show content. | Only this one has text that can react to focus. Only CollapsePanel has room for content. Not found in CollapsePanel: what it is for. |
| [Chip.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-chip-clearbutton.md) | @spark-ui/components | React | 82.8 | Both are buttons. Both can take focus, have text that can be pressed, have a button that can show content, and have a button in text. | Only this one has text that can react to focus, respond to keys and take focus. Only Chip.ClearButton has a button that can take focus, carry a label and be disabled. |
| [IconButtonNestedSlottable](repo-ssr-testing-apps-ssr-testing-app-slot-server-iconbuttonnestedslottable.md) | @repo/ssr-testing | React | 38.8 | Both are buttons. Both have a button that can show content and be pressed, and have text that can show content. | Only this one has text that can react to focus, respond to keys and take focus. Only IconButtonNestedSlottable has a button. |
| [ToolbarLink](radix-ui-react-toolbar-toolbarlink.md) | @radix-ui/react-toolbar | React | 75.5 | Both have text that can react to focus, respond to keys, take focus and be pressed. | This one is a button and ToolbarLink is a link. Only this one has a button that can be pressed, and has a button in text. Only ToolbarLink has a link that can respond to keys and go somewhere, and has a link in text. |
| [TooltipTriggerDetachTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerdetachtest.md) | tests | Svelte | 73.3 | Both are buttons. Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one has text that can react to focus, respond to keys and take focus. Only TooltipTriggerDetachTest has a button. |
