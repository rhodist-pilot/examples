---
name: ComboboxInputGroup
repository: mui/base-ui
source: combobox/input-group/ComboboxInputGroup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 82.8
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ComboboxInputGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxInputGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxInputGroup"]{1.0000, 1.0000, 0.8000, 0.5714, 0.8572, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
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

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 22485 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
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
    ContextMenuGroup: [0.49, 0.30]
    ContextMenuRadioGroup: [0.49, 0.30]
    DropdownMenuGroup: [0.49, 0.32]
    DropdownMenuRadioGroup: [0.49, 0.32]
    MenubarGroup: [0.49, 0.28]
    MenubarRadioGroup: [0.49, 0.28]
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
| [MenuGroup](../rhodist-pilot-primitives/radix-ui-react-menu-menugroup.md) | @radix-ui/react-menu | React | 59.9 | Both are groups. Both have a group that can show content. | Only this one has a group that can be pressed. |
| [MenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-menu-menuradiogroup.md) | @radix-ui/react-menu | React | 51.9 | Both are groups. Both have a group that can show content. | Only this one has a group that can be pressed. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
