---
name: ToolbarToggleGroup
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
rhodist version: source-253f0ffe9790
---

# ToolbarToggleGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToolbarToggleGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ToolbarToggleGroup"]{1.0000, 0.8000, 0.0714, 0.7000, 0.7143, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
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
  p0["ToggleGroupPrimitive.Root"] --> c["ToolbarToggleGroup"]
```

## Similarity

```mermaid
quadrantChart
    title ToolbarToggleGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToolbarToggleGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    ToggleGroup: [0.65, 0.56]
    Toolbar · radix-ui/react-toolbar: [0.47, 0.63]
    Toolbar · bits-ui: [0.38, 0.47]
    Table.BulkBar: [0.33, 0.63]
    RadioGroup: [0.24, 0.66]
    ComboboxPopup: [0.21, 0.46]
    Menubar: [0.21, 0.60]
    RovingFocusGroup: [0.21, 0.21]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToggleGroup](radix-ui-react-toggle-group-togglegroup.md) | @radix-ui/react-toggle-group | React | 76.0 | Both are toolbars. Both can react to focus and take focus, have a toolbar that can show content, and have a radio group that can show content. | — |
| [Toolbar · @radix-ui/react-toolbar](radix-ui-react-toolbar-toolbar.md) | @radix-ui/react-toolbar | React | 80.2 | Both are toolbars. Both can react to focus, take focus and be pressed, and have a toolbar that can show content. | Only this one can appear only sometimes. Only Toolbar · @radix-ui/react-toolbar has a toolbar that can run in a set direction. |
| [Toolbar · bits-ui](../rhodist-pilot-bits-ui/bits-ui-toolbar.md) | bits-ui | Svelte | 70.9 | Both are toolbars. Both can appear only sometimes, and have a toolbar that can show content. | Only this one can react to focus and take focus, and has a radio group that can show content. Only Toolbar · bits-ui has room for content. |
| [Table.BulkBar](../rhodist-pilot-spark-web/spark-ui-components-table-bulkbar.md) | @spark-ui/components | React | 80.3 | Both are toolbars. Both have a toolbar that can show content. | Only this one can react to focus and take focus, and has a radio group that can show content. Only Table.BulkBar has a toolbar that can carry a label. |
| [RadioGroup](radix-ui-react-radio-group-radiogroup.md) | @radix-ui/react-radio-group | React | 81.8 | Both can react to focus, take focus and be pressed, and have a radio group that can show content. | This one is a toolbar and RadioGroup is a radio group. Only this one can appear only sometimes. Only RadioGroup has a radio group that can be disabled, run in a set direction and be required. |
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 70.2 | Both can react to focus, take focus, be pressed and appear only sometimes. | Only ComboboxPopup has text that can carry a label. Not found in ComboboxPopup: what it is for. |
| [Menubar](radix-ui-react-menubar-menubar.md) | @radix-ui/react-menubar | React | 78.4 | Both can react to focus, take focus, be pressed and show content. | This one is a toolbar and Menubar is a menu bar. Only this one can appear only sometimes. |
| [RovingFocusGroup](radix-ui-react-roving-focus-rovingfocusgroup.md) | @radix-ui/react-roving-focus | React | 55.2 | Both can react to focus, take focus, be pressed and show content. | Only this one can appear only sometimes. Not found in RovingFocusGroup: what it is for. |
