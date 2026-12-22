---
name: ToggleGroup
repository: rhodist-pilot/primitives
source: packages/react/toggle-group/src/toggle-group.tsx
framework: React
written or installed: written
owner: none
score: 76.02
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

# ToggleGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToggleGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ToggleGroup"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7400, 0.7143, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeToggleGroup, type. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.div"] --> c["ToggleGroup"]
  p1["RovingFocusGroup.Root"] --> c
  p2["ToggleGroupImpl"] --> c
  p3["ToggleGroupImplMultiple"] --> c
  p4["ToggleGroupImplSingle"] --> c
  c --> u0["ToolbarToggleGroup"]
```

**Components built on ToggleGroup**

- [ToolbarToggleGroup](radix-ui-react-toolbar-toolbartogglegroup.md)

## Similarity

```mermaid
quadrantChart
    title ToggleGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToggleGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    ToolbarToggleGroup: [0.65, 0.44]
    Toolbar · radix-ui/react-toolbar: [0.47, 0.57]
    Toolbar · bits-ui: [0.38, 0.41]
    Table.BulkBar: [0.33, 0.57]
    RadioGroup: [0.24, 0.60]
    ComboboxPopup: [0.21, 0.40]
    Menubar: [0.21, 0.54]
    RovingFocusGroup: [0.21, 0.15]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToolbarToggleGroup](radix-ui-react-toolbar-toolbartogglegroup.md) | @radix-ui/react-toolbar | React | 72.4 | Both are toolbars. Both can react to focus and take focus, have a toolbar that can show content, and have a radio group that can show content. | — |
| [Toolbar · @radix-ui/react-toolbar](radix-ui-react-toolbar-toolbar.md) | @radix-ui/react-toolbar | React | 80.2 | Both are toolbars. Both can react to focus, take focus and be pressed, and have a toolbar that can show content. | Only this one can appear only sometimes. Only Toolbar · @radix-ui/react-toolbar has a toolbar that can run in a set direction. |
| [Toolbar · bits-ui](../rhodist-pilot-bits-ui/bits-ui-toolbar.md) | bits-ui | Svelte | 70.9 | Both are toolbars. Both can appear only sometimes, and have a toolbar that can show content. | Only this one can react to focus and take focus, and has a radio group that can show content. Only Toolbar · bits-ui has room for content. |
| [Table.BulkBar](../rhodist-pilot-spark-web/spark-ui-components-table-bulkbar.md) | @spark-ui/components | React | 80.3 | Both are toolbars. Both have a toolbar that can show content. | Only this one can react to focus and take focus, and has a radio group that can show content. Only Table.BulkBar has a toolbar that can carry a label. |
| [RadioGroup](radix-ui-react-radio-group-radiogroup.md) | @radix-ui/react-radio-group | React | 81.8 | Both can react to focus, take focus and be pressed, and have a radio group that can show content. | This one is a toolbar and RadioGroup is a radio group. Only this one can appear only sometimes. Only RadioGroup has a radio group that can be disabled, run in a set direction and be required. |
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 70.2 | Both can react to focus, take focus, be pressed and appear only sometimes. | Only ComboboxPopup has text that can carry a label. Not found in ComboboxPopup: what it is for. |
| [Menubar](radix-ui-react-menubar-menubar.md) | @radix-ui/react-menubar | React | 78.4 | Both can react to focus, take focus, be pressed and show content. | This one is a toolbar and Menubar is a menu bar. Only this one can appear only sometimes. |
| [RovingFocusGroup](radix-ui-react-roving-focus-rovingfocusgroup.md) | @radix-ui/react-roving-focus | React | 55.2 | Both can react to focus, take focus, be pressed and show content. | Only this one can appear only sometimes. Not found in RovingFocusGroup: what it is for. |
