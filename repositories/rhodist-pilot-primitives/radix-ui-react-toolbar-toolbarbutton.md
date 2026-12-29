---
name: ToolbarButton
repository: rhodist-pilot/primitives
source: packages/react/toolbar/src/toolbar.tsx
framework: React
written or installed: written
owner: none
score: 76.32
findings:
  - component description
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
rhodist version: source-104857db1256
---

# ToolbarButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToolbarButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ToolbarButton"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7000, 0.7143, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: \_\_scopeToolbar. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
    ToolbarToggleItem: [0.74, 0.44]
    ToggleGroupItem: [0.58, 0.50]
    RovingFocusGroupItem: [0.55, 0.32]
    CollapsePanel: [0.41, 0.41]
    Chip.ClearButton: [0.40, 0.61]
    IconButtonNestedSlottable: [0.39, 0.03]
    ToolbarLink: [0.38, 0.50]
    TooltipTriggerDetachTest: [0.35, 0.45]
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
| [ToolbarLink](radix-ui-react-toolbar-toolbarlink.md) | @radix-ui/react-toolbar | React | 76.3 | Both have text that can react to focus, respond to keys, take focus and be pressed. | This one is a button and ToolbarLink is a link. Only this one has a button that can be pressed, and has a button in text. Only ToolbarLink has a link that can respond to keys and go somewhere, and has a link in text. |
| [TooltipTriggerDetachTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerdetachtest.md) | tests | Svelte | 73.3 | Both are buttons. Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one has text that can react to focus, respond to keys and take focus. Only TooltipTriggerDetachTest has a button. |
