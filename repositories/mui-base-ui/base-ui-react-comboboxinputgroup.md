---
name: ComboboxInputGroup
repository: mui/base-ui
source: combobox/input-group/ComboboxInputGroup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.76
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ComboboxInputGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxInputGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxInputGroup"]{1.0000, 1.0000, 0.8000, 0.5714, 0.8572, 0.9167, 1.0000, 0.0000, 1.0000, 1.0000}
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
- **Bundle size.** The component's code is 22.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ComboboxInputGroup.mjs:21`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxInputGroup.mjs:22`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxInputGroup.mjs:23`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

## Similarity

```mermaid
quadrantChart
    title ComboboxInputGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxInputGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuGroup: [0.49, 0.28]
    ContextMenuRadioGroup: [0.49, 0.28]
    DropdownMenuGroup: [0.49, 0.30]
    DropdownMenuRadioGroup: [0.49, 0.30]
    MenubarGroup: [0.49, 0.27]
    MenubarRadioGroup: [0.49, 0.27]
    MenuGroup: [0.49, 0.12]
    MenuRadioGroup: [0.49, 0.03]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuGroup](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenugroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both are groups. Both have a group that can show content. | Only this one has a group that can be pressed. |
| [ContextMenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuradiogroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both are groups. Both have a group that can show content. | Only this one has a group that can be pressed. |
| [DropdownMenuGroup](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenugroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are groups. Both have a group that can show content. | Only this one has a group that can be pressed. |
| [DropdownMenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuradiogroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are groups. Both have a group that can show content. | Only this one has a group that can be pressed. |
| [MenubarGroup](../rhodist-pilot-primitives/radix-ui-react-menubar-menubargroup.md) | @radix-ui/react-menubar | React | 69.8 | Both are groups. Both have a group that can show content. | Only this one has a group that can be pressed. |
| [MenubarRadioGroup](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarradiogroup.md) | @radix-ui/react-menubar | React | 69.8 | Both are groups. Both have a group that can show content. | Only this one has a group that can be pressed. |
| [MenuGroup](../rhodist-pilot-primitives/radix-ui-react-menu-menugroup.md) | @radix-ui/react-menu | React | 60.7 | Both are groups. Both have a group that can show content. | Only this one has a group that can be pressed. |
| [MenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-menu-menuradiogroup.md) | @radix-ui/react-menu | React | 51.9 | Both are groups. Both have a group that can show content. | Only this one has a group that can be pressed. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
