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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 29983 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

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
    Toolbar · radix-ui/react-toolbar: [0.34, 0.48]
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
| [Toolbar · @radix-ui/react-toolbar](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbar.md) | @radix-ui/react-toolbar | React | 79.4 | Both are toolbars. Both have a toolbar that can show content. | Only this one has a toolbar that can carry a label, and has room for content in a toolbar. Only Toolbar · @radix-ui/react-toolbar can react to focus and take focus, and has a toolbar that can run in a set direction. |
| [ToggleGroup](../rhodist-pilot-primitives/radix-ui-react-toggle-group-togglegroup.md) | @radix-ui/react-toggle-group | React | 76.0 | Both are toolbars. Both have a toolbar that can show content. | Only this one has a toolbar that can carry a label. Only ToggleGroup can react to focus and take focus, and has a radio group that can show content. |
| [ToolbarToggleGroup](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbartogglegroup.md) | @radix-ui/react-toolbar | React | 72.4 | Both are toolbars. Both have a toolbar that can show content. | Only this one has a toolbar that can carry a label. Only ToolbarToggleGroup can react to focus and take focus, and has a radio group that can show content. |
| [Avatar.User](spark-ui-components-avatar-user.md) | @spark-ui/components | React | 80.3 | Both can carry a label and show content. | Not found in Avatar.User: what it is for. |
| [Combobox.Popover](spark-ui-components-combobox-popover.md) | @spark-ui/components | React | 81.2 | Both can carry a label and show content. | Not found in Combobox.Popover: what it is for. |
| [Dropdown.Popover](spark-ui-components-dropdown-popover.md) | @spark-ui/components | React | 79.3 | Both can carry a label and show content. | Not found in Dropdown.Popover: what it is for. |
| [ModalNavigationDrawer](../compose-material3/material3-modalnavigationdrawer.md) | material3 | Jetpack Compose | 84.0 | Both can carry a label and show content. | Only ModalNavigationDrawer has room for content. Not found in ModalNavigationDrawer: what it is for. |
