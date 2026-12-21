---
name: Toolbar
repository: rhodist-pilot/primitives
source: packages/react/toolbar/src/toolbar.tsx
framework: React
written or installed: written
owner: none
score: 79.37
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

# Toolbar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Toolbar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Toolbar"]{1.0000, 1.0000, 0.9000, 0.0714, 0.7000, 0.7143, 1.0000, 1.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: orientation, loop, dir, \_\_scopeToolbar. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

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
  p0["Primitive.div"] --> c["Toolbar"]
  p1["RovingFocusGroup.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Toolbar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Toolbar · radix-ui/react-toolbar: [0.93, 0.50] radius: 8, color: #1a7f37
    ToggleGroup: [0.47, 0.44]
    ToolbarToggleGroup: [0.47, 0.38]
    Toolbar · bits-ui: [0.36, 0.36]
    Table.BulkBar: [0.34, 0.52]
    TabsList: [0.19, 0.49]
    MenuFilterPopup: [0.16, 0.53]
    MenuPopupPlain: [0.16, 0.24]
    Menubar: [0.14, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToggleGroup](radix-ui-react-toggle-group-togglegroup.md) | @radix-ui/react-toggle-group | React | 76.0 | Both are toolbars. Both can react to focus, take focus and be pressed, and have a toolbar that can show content. | Only this one has a toolbar that can run in a set direction. Only ToggleGroup can appear only sometimes. |
| [ToolbarToggleGroup](radix-ui-react-toolbar-toolbartogglegroup.md) | @radix-ui/react-toolbar | React | 72.4 | Both are toolbars. Both can react to focus, take focus and be pressed, and have a toolbar that can show content. | Only this one has a toolbar that can run in a set direction. Only ToolbarToggleGroup can appear only sometimes. |
| [Toolbar · bits-ui](../rhodist-pilot-bits-ui/bits-ui-toolbar.md) | bits-ui | Svelte | 70.9 | Both are toolbars. Both have a toolbar that can show content. | Only this one can react to focus and take focus, and has a toolbar that can run in a set direction. Only Toolbar · bits-ui can appear only sometimes, and has room for content in a toolbar. |
| [Table.BulkBar](../rhodist-pilot-spark-web/spark-ui-components-table-bulkbar.md) | @spark-ui/components | React | 80.3 | Both are toolbars. Both have a toolbar that can show content. | Only this one can react to focus and take focus, and has a toolbar that can run in a set direction. Only Table.BulkBar has a toolbar that can carry a label, and has room for content in a toolbar. |
| [TabsList](radix-ui-react-tabs-tabslist.md) | @radix-ui/react-tabs | React | 78.8 | Both can run in a set direction, react to focus, take focus and be pressed. | This one is a toolbar and TabsList is a tab list. |
| [MenuFilterPopup](../mui-base-ui/base-ui-react-menufilterpopup.md) | @base-ui/react | React | 81.4 | Both can run in a set direction, react to focus and show content. | This one is a toolbar and MenuFilterPopup is a dialog. Only this one can take focus and be pressed. Only MenuFilterPopup can respond to keys and carry a label. |
| [MenuPopupPlain](../mui-base-ui/base-ui-react-menupopupplain.md) | @base-ui/react | React | 64.0 | Both can run in a set direction, react to focus and show content. | Only this one can take focus and be pressed. Only MenuPopupPlain can respond to keys and carry a label. Not found in MenuPopupPlain: what it is for. |
| [Menubar](radix-ui-react-menubar-menubar.md) | @radix-ui/react-menubar | React | 77.1 | Both can react to focus, take focus, be pressed and show content. | This one is a toolbar and Menubar is a menu bar. Only this one has a toolbar that can run in a set direction. |
