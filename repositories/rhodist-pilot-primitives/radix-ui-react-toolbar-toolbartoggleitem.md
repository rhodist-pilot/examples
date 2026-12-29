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
rhodist version: source-104857db1256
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

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
    ToolbarButton: [0.74, 0.56]
    Toggle · base-ui/react: [0.45, 0.67]
    ToggleGroup.Toggle: [0.45, 0.66]
    Toggle · radix-ui/react-toggle: [0.44, 0.74]
    RovingFocusGroupItem: [0.43, 0.39]
    VueSwitch: [0.43, 0.61]
    Toggle · bits-ui: [0.41, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToggleGroupItem](radix-ui-react-toggle-group-togglegroupitem.md) | @radix-ui/react-toggle-group | React | 76.3 | Both have a button that can stay pressed, and have text that can react to focus, respond to keys and take focus. | Not found in ToggleGroupItem: what it is for. |
| [ToolbarButton](radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 76.3 | Both are buttons. Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has a button that can stay pressed. |
| [Toggle · @base-ui/react](../mui-base-ui/base-ui-react-toggle.md) | @base-ui/react | React | 82.7 | Both are buttons. Both can appear only sometimes, and have a button that can stay pressed, show content and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. |
| [ToggleGroup.Toggle](../rhodist-pilot-spark-web/spark-ui-components-togglegroup-toggle.md) | @spark-ui/components | React | 82.0 | Both are buttons. Both can appear only sometimes, and have a button that can stay pressed, show content and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. |
| [Toggle · @radix-ui/react-toggle](radix-ui-react-toggle-toggle.md) | @radix-ui/react-toggle | React | 86.8 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. |
| [RovingFocusGroupItem](radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both have text that can react to focus, respond to keys, take focus and be pressed. | Only this one has a button that can stay pressed, show content and be pressed. Only RovingFocusGroupItem has room for content in text. Not found in RovingFocusGroupItem: what it is for. |
| [VueSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-vueswitch.md) | @fixture/feature-stated-role | Vue | 79.2 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. Only VueSwitch has room for content in a button. |
| [Toggle · bits-ui](../rhodist-pilot-bits-ui/bits-ui-toggle.md) | bits-ui | Svelte | 72.7 | Both are buttons. Both can appear only sometimes, and have a button that can stay pressed, show content and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. Only Toggle · bits-ui has a button that can be disabled, and has room for content in a button and room for content. |
