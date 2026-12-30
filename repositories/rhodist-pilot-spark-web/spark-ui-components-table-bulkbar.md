---
name: Table.BulkBar
repository: rhodist-pilot/spark-web
source: packages/components/src/table/TableBulkBar.tsx
framework: React
written or installed: written
owner: none
score: 80.32
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Table.BulkBar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Table.BulkBar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Table.BulkBar"]{1.0000, 1.0000, 0.6667, 0.6875, 0.7800, 0.1667, 1.0000, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 30.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["TableBulkBarContext"] --> c["Table.BulkBar"]
```

## Similarity

```mermaid
quadrantChart
    title Table.BulkBar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Table.BulkBar: [0.93, 0.50] radius: 8, color: #1a7f37
    Toolbar · bits-ui: [0.50, 0.34]
    Toolbar · radix-ui/react-toolbar: [0.34, 0.50]
    ToggleGroup: [0.33, 0.43]
    ToolbarToggleGroup: [0.33, 0.37]
    Avatar.User: [0.20, 0.50]
    Combobox.Popover: [0.20, 0.52]
    Dropdown.Popover: [0.20, 0.48]
    ModalNavigationDrawer: [0.20, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Toolbar · bits-ui](../rhodist-pilot-bits-ui/bits-ui-toolbar.md) | bits-ui | Svelte | 70.9 | Both are toolbars. Both have a toolbar that can show content, and have room for content in a toolbar. | Only this one has a toolbar that can carry a label. Only Toolbar · bits-ui can appear only sometimes, and has room for content. |
| [Toolbar · @radix-ui/react-toolbar](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbar.md) | @radix-ui/react-toolbar | React | 80.2 | Both are toolbars. Both have a toolbar that can show content. | Only this one has a toolbar that can carry a label, and has room for content in a toolbar. Only Toolbar · @radix-ui/react-toolbar can react to focus and take focus, and has a toolbar that can run in a set direction. |
| [ToggleGroup](../rhodist-pilot-primitives/radix-ui-react-toggle-group-togglegroup.md) | @radix-ui/react-toggle-group | React | 76.0 | Both are toolbars. Both have a toolbar that can show content. | Only this one has a toolbar that can carry a label. Only ToggleGroup can react to focus and take focus, and has a radio group that can show content. |
| [ToolbarToggleGroup](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbartogglegroup.md) | @radix-ui/react-toolbar | React | 72.4 | Both are toolbars. Both have a toolbar that can show content. | Only this one has a toolbar that can carry a label. Only ToolbarToggleGroup can react to focus and take focus, and has a radio group that can show content. |
| [Avatar.User](spark-ui-components-avatar-user.md) | @spark-ui/components | React | 80.3 | Both can carry a label and show content. | Not found in Avatar.User: what it is for. |
| [Combobox.Popover](spark-ui-components-combobox-popover.md) | @spark-ui/components | React | 81.2 | Both can carry a label and show content. | Not found in Combobox.Popover: what it is for. |
| [Dropdown.Popover](spark-ui-components-dropdown-popover.md) | @spark-ui/components | React | 79.3 | Both can carry a label and show content. | Not found in Dropdown.Popover: what it is for. |
| [ModalNavigationDrawer](../compose-material3/material3-modalnavigationdrawer.md) | material3 | Jetpack Compose | 84.0 | Both can carry a label and show content. | Only ModalNavigationDrawer has room for content. Not found in ModalNavigationDrawer: what it is for. |
