---
name: Divider
repository: rhodist-pilot/spark-web
source: packages/components/src/divider/Divider.tsx
framework: React
written or installed: written
owner: none
score: 83.86
findings:
  - component description
  - edge case coverage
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
  - DropdownMenuSeparator
  - Menu.Separator
  - MenubarSeparator
  - MenuSeparator
  - Separator
  - ToolbarSeparator
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Divider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Divider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Divider"]{1.0000, 0.9365, 0.6875, 0.7400, 0.1667, 0.9167, 0.8819, 1.0000, 0.7000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, ref, className, writingMode, role. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Divider.stories.tsx:28`: Headings must have content and the content must be accessible by a screen reader.
  - `Divider.stories.tsx:47`: Headings must have content and the content must be accessible by a screen reader.

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BaseSeparator"] --> c["Divider"]
  c --> u0["A11yDivider"]
```

**Components built on Divider**

- [A11yDivider](spark-a11ydivider.md)

## Similarity

```mermaid
quadrantChart
    title Divider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Divider: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuSeparator: [0.83, 0.28]
    DropdownMenuSeparator: [0.83, 0.30]
    Menu.Separator: [0.83, 0.31]
    MenubarSeparator: [0.83, 0.27]
    MenuSeparator: [0.83, 0.11]
    Separator: [0.83, 0.51]
    ToolbarSeparator: [0.83, 0.44]
    WaDivider: [0.60, 0.44]
```

The most similar is ContextMenuSeparator. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuseparator.md) | @radix-ui/react-context-menu | React | 70.7 | Both are separators. Both have a separator that can show content and run in a set direction. | Only this one has room for content. |
| [DropdownMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuseparator.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are separators. Both have a separator that can show content and run in a set direction. | Only this one has room for content. |
| [Menu.Separator](spark-ui-components-menu-separator.md) | @spark-ui/components | React | 72.4 | Both are separators. Both have a separator that can show content and run in a set direction. | Only this one has room for content. |
| [MenubarSeparator](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarseparator.md) | @radix-ui/react-menubar | React | 69.8 | Both are separators. Both have a separator that can show content and run in a set direction. | Only this one has room for content. |
| [MenuSeparator](../rhodist-pilot-primitives/radix-ui-react-menu-menuseparator.md) | @radix-ui/react-menu | React | 60.7 | Both are separators. Both have a separator that can show content and run in a set direction. | Only this one has room for content. |
| [Separator](../mui-base-ui/base-ui-react-separator.md) | @base-ui/react | React | 84.3 | Both are separators. Both have a separator that can show content and run in a set direction. | Only this one has room for content. |
| [ToolbarSeparator](../mui-base-ui/base-ui-react-toolbarseparator.md) | @base-ui/react | React | 80.3 | Both are separators. Both have a separator that can show content and run in a set direction. | Only this one has room for content. |
| [WaDivider](../rhodist-pilot-webawesome/awesome-me-webawesome-wadivider.md) | @awesome.me/webawesome | Lit | 80.2 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has a separator that can show content, and has room for content. Only WaDivider has room for content in a separator. |
