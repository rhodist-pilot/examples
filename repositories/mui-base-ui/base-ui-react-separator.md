---
name: Separator
repository: mui/base-ui
source: separator/Separator.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.33
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input defaults
  - null tolerance
  - semantic elements
very similar components:
  - ContextMenuSeparator
  - Divider
  - DropdownMenuSeparator
  - Menu.Separator
  - MenubarSeparator
  - MenuSeparator
  - ToolbarSeparator
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Separator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Separator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Separator"]{0.8000, 1.0000, 0.8500, 0.5714, 0.8572, 1.0000, 1.0000, 0.2500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `Separator.mjs:14`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `Separator.mjs:15`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `Separator.mjs:17`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["Separator"] --> u0["Divider"]
  c --> u1["Menu.Separator"]
  c --> u2["ToolbarSeparator"]
```

**Components built on Separator**

- [Divider](../rhodist-pilot-spark-web/spark-ui-components-divider.md)
- [Menu.Separator](../rhodist-pilot-spark-web/spark-ui-components-menu-separator.md)
- [ToolbarSeparator](base-ui-react-toolbarseparator.md)

## Similarity

```mermaid
quadrantChart
    title Separator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Separator: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuSeparator: [0.86, 0.29]
    DropdownMenuSeparator: [0.86, 0.31]
    Menu.Separator: [0.86, 0.32]
    MenubarSeparator: [0.86, 0.27]
    MenuSeparator: [0.86, 0.11]
    ToolbarSeparator: [0.86, 0.45]
    Divider: [0.83, 0.51]
    WaDivider: [0.61, 0.45]
```

The most similar is ContextMenuSeparator. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuseparator.md) | @radix-ui/react-context-menu | React | 70.7 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [DropdownMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuseparator.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [Menu.Separator](../rhodist-pilot-spark-web/spark-ui-components-menu-separator.md) | @spark-ui/components | React | 72.4 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [MenubarSeparator](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarseparator.md) | @radix-ui/react-menubar | React | 69.8 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [MenuSeparator](../rhodist-pilot-primitives/radix-ui-react-menu-menuseparator.md) | @radix-ui/react-menu | React | 59.9 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [ToolbarSeparator](base-ui-react-toolbarseparator.md) | @base-ui/react | React | 80.3 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [Divider](../rhodist-pilot-spark-web/spark-ui-components-divider.md) | @spark-ui/components | React | 83.9 | Both are separators. Both have a separator that can show content and run in a set direction. | Only Divider has room for content. |
| [WaDivider](../rhodist-pilot-webawesome/awesome-me-webawesome-wadivider.md) | @awesome.me/webawesome | Lit | 80.2 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has a separator that can show content. Only WaDivider has room for content in a separator. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
