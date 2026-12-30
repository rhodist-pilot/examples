---
name: Toolbar
repository: rhodist-pilot/primitives
source: packages/react/toolbar/src/toolbar.tsx
framework: React
written or installed: written
owner: none
score: 80.21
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
rhodist version: source-253f0ffe9790
---

# Toolbar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Toolbar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Toolbar"]{1.0000, 1.0000, 0.9000, 0.0714, 0.7000, 0.7143, 1.0000, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: orientation, loop, dir, \_\_scopeToolbar. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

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
    ToggleGroup: [0.47, 0.43]
    ToolbarToggleGroup: [0.47, 0.37]
    Toolbar · bits-ui: [0.36, 0.34]
    Table.BulkBar: [0.34, 0.50]
    TabsList: [0.19, 0.49]
    MenuFilterPopup: [0.16, 0.52]
    MenuPopupPlain: [0.16, 0.25]
    Menubar: [0.14, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToggleGroup](radix-ui-react-toggle-group-togglegroup.md) | @radix-ui/react-toggle-group | React | 76.0 | Both are toolbars. Both can react to focus, take focus and be pressed, and have a toolbar that can show content. | Only this one has a toolbar that can run in a set direction. Only ToggleGroup can appear only sometimes. |
| [ToolbarToggleGroup](radix-ui-react-toolbar-toolbartogglegroup.md) | @radix-ui/react-toolbar | React | 72.4 | Both are toolbars. Both can react to focus, take focus and be pressed, and have a toolbar that can show content. | Only this one has a toolbar that can run in a set direction. Only ToolbarToggleGroup can appear only sometimes. |
| [Toolbar · bits-ui](../rhodist-pilot-bits-ui/bits-ui-toolbar.md) | bits-ui | Svelte | 70.9 | Both are toolbars. Both have a toolbar that can show content. | Only this one can react to focus and take focus, and has a toolbar that can run in a set direction. Only Toolbar · bits-ui can appear only sometimes, and has room for content in a toolbar. |
| [Table.BulkBar](../rhodist-pilot-spark-web/spark-ui-components-table-bulkbar.md) | @spark-ui/components | React | 80.3 | Both are toolbars. Both have a toolbar that can show content. | Only this one can react to focus and take focus, and has a toolbar that can run in a set direction. Only Table.BulkBar has a toolbar that can carry a label, and has room for content in a toolbar. |
| [TabsList](radix-ui-react-tabs-tabslist.md) | @radix-ui/react-tabs | React | 79.6 | Both can run in a set direction, react to focus, take focus and be pressed. | This one is a toolbar and TabsList is a tab list. |
| [MenuFilterPopup](../mui-base-ui/base-ui-react-menufilterpopup.md) | @base-ui/react | React | 81.4 | Both can run in a set direction, react to focus and show content. | This one is a toolbar and MenuFilterPopup is a dialog. Only this one can take focus and be pressed. Only MenuFilterPopup can respond to keys and carry a label. |
| [MenuPopupPlain](../mui-base-ui/base-ui-react-menupopupplain.md) | @base-ui/react | React | 64.9 | Both can run in a set direction, react to focus and show content. | Only this one can take focus and be pressed. Only MenuPopupPlain can respond to keys and carry a label. Not found in MenuPopupPlain: what it is for. |
| [Menubar](radix-ui-react-menubar-menubar.md) | @radix-ui/react-menubar | React | 78.4 | Both can react to focus, take focus, be pressed and show content. | This one is a toolbar and Menubar is a menu bar. Only this one has a toolbar that can run in a set direction. |
