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
rhodist version: source-28849daf2d67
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
