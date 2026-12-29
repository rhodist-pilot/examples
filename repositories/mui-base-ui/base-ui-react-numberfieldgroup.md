---
name: NumberFieldGroup
repository: mui/base-ui
source: number-field/group/NumberFieldGroup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 84.62
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - null tolerance
very similar components:
  - ContextMenuGroup
  - ContextMenuRadioGroup
  - DropdownMenuGroup
  - DropdownMenuRadioGroup
  - MenubarGroup
  - MenubarRadioGroup
  - MenuGroup
  - MenuRadioGroup
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NumberFieldGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NumberFieldGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["NumberFieldGroup"]{1.0000, 1.0000, 0.8000, 0.5714, 0.8572, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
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

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `NumberFieldGroup.mjs:16`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `NumberFieldGroup.mjs:17`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `NumberFieldGroup.mjs:18`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

## Similarity

```mermaid
quadrantChart
    title NumberFieldGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NumberFieldGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuGroup: [0.75, 0.27]
    ContextMenuRadioGroup: [0.75, 0.27]
    DropdownMenuGroup: [0.75, 0.29]
    DropdownMenuRadioGroup: [0.75, 0.29]
    MenubarGroup: [0.75, 0.25]
    MenubarRadioGroup: [0.75, 0.25]
    MenuGroup: [0.75, 0.10]
    MenuRadioGroup: [0.75, 0.03]
```

The most similar is ContextMenuGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuGroup](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenugroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both are groups. Both have a group that can show content. | — |
| [ContextMenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuradiogroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both are groups. Both have a group that can show content. | — |
| [DropdownMenuGroup](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenugroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are groups. Both have a group that can show content. | — |
| [DropdownMenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuradiogroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are groups. Both have a group that can show content. | — |
| [MenubarGroup](../rhodist-pilot-primitives/radix-ui-react-menubar-menubargroup.md) | @radix-ui/react-menubar | React | 69.8 | Both are groups. Both have a group that can show content. | — |
| [MenubarRadioGroup](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarradiogroup.md) | @radix-ui/react-menubar | React | 69.8 | Both are groups. Both have a group that can show content. | — |
| [MenuGroup](../rhodist-pilot-primitives/radix-ui-react-menu-menugroup.md) | @radix-ui/react-menu | React | 60.7 | Both are groups. Both have a group that can show content. | — |
| [MenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-menu-menuradiogroup.md) | @radix-ui/react-menu | React | 51.9 | Both are groups. Both have a group that can show content. | — |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
