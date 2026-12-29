---
name: Separator
repository: mui/base-ui
source: separator/Separator.mjs
framework: React
written or installed: installed
author: MUI Team
score: 84.29
findings:
  - component description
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
rhodist version: source-104857db1256
---

# Separator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Separator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Separator"]{0.8000, 1.0000, 0.8500, 0.5714, 0.8572, 1.0000, 1.0000, 0.2500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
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
    ContextMenuSeparator: [0.86, 0.27]
    DropdownMenuSeparator: [0.86, 0.29]
    Menu.Separator: [0.86, 0.30]
    MenubarSeparator: [0.86, 0.26]
    MenuSeparator: [0.86, 0.11]
    ToolbarSeparator: [0.86, 0.43]
    Divider: [0.83, 0.49]
    WaDivider: [0.61, 0.43]
```

The most similar is ContextMenuSeparator. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuseparator.md) | @radix-ui/react-context-menu | React | 70.7 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [DropdownMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuseparator.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [Menu.Separator](../rhodist-pilot-spark-web/spark-ui-components-menu-separator.md) | @spark-ui/components | React | 72.4 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [MenubarSeparator](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarseparator.md) | @radix-ui/react-menubar | React | 69.8 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [MenuSeparator](../rhodist-pilot-primitives/radix-ui-react-menu-menuseparator.md) | @radix-ui/react-menu | React | 60.7 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [ToolbarSeparator](base-ui-react-toolbarseparator.md) | @base-ui/react | React | 80.3 | Both are separators. Both have a separator that can show content and run in a set direction. | — |
| [Divider](../rhodist-pilot-spark-web/spark-ui-components-divider.md) | @spark-ui/components | React | 83.9 | Both are separators. Both have a separator that can show content and run in a set direction. | Only Divider has room for content. |
| [WaDivider](../rhodist-pilot-webawesome/awesome-me-webawesome-wadivider.md) | @awesome.me/webawesome | Lit | 80.2 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has a separator that can show content. Only WaDivider has room for content in a separator. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
