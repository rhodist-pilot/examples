---
name: Menu.Separator
repository: rhodist-pilot/spark-web
source: packages/components/src/menu/MenuSeparator.tsx
framework: React
written or installed: written
owner: none
score: 72.4
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - ContextMenuSeparator
  - Divider
  - DropdownMenuSeparator
  - MenubarSeparator
  - MenuSeparator
  - Separator
  - ToolbarSeparator
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Menu.Separator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menu.Separator
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Menu.Separator"]{1.0000, 0.6000, 0.5625, 0.7400, 0.1667, 0.9167, 0.8819, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 746.4 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, @floating-ui/core. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseMenu.Separator"] --> c["Menu.Separator"]
  c --> u0["A11yMenu"]
```

**Components built on Menu.Separator**

- [A11yMenu](spark-a11ymenu.md)

## Similarity

```mermaid
quadrantChart
    title Menu.Separator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menu.Separator: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuSeparator: [0.86, 0.47]
    DropdownMenuSeparator: [0.86, 0.49]
    MenubarSeparator: [0.86, 0.46]
    MenuSeparator: [0.86, 0.29]
    Separator: [0.86, 0.68]
    ToolbarSeparator: [0.86, 0.63]
    Divider: [0.83, 0.69]
    WaDivider: [0.61, 0.63]
```

The most similar is ContextMenuSeparator. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuseparator.md) | @radix-ui/react-context-menu | React | 70.7 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [DropdownMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuseparator.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [MenubarSeparator](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarseparator.md) | @radix-ui/react-menubar | React | 69.8 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [MenuSeparator](../rhodist-pilot-primitives/radix-ui-react-menu-menuseparator.md) | @radix-ui/react-menu | React | 59.9 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [Separator](../mui-base-ui/base-ui-react-separator.md) | @base-ui/react | React | 83.3 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [ToolbarSeparator](../mui-base-ui/base-ui-react-toolbarseparator.md) | @base-ui/react | React | 80.3 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [Divider](spark-ui-components-divider.md) | @spark-ui/components | React | 83.9 | Both are separators. Both have a separator that can show content and run in a set direction. | Only Divider has room for content. |
| [WaDivider](../rhodist-pilot-webawesome/awesome-me-webawesome-wadivider.md) | @awesome.me/webawesome | Lit | 80.2 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has a separator that can show content. Only WaDivider has room for content in a separator. |
