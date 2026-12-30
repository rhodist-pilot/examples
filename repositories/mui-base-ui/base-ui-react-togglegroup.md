---
name: ToggleGroup
repository: mui/base-ui
source: toggle-group/ToggleGroup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.11
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ToggleGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToggleGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["ToggleGroup"]{1.0000, 1.0000, 1.0000, 0.0000, 0.8572, 0.8917, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 38.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 5.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositeRoot"] --> c["ToggleGroup · @base-ui/react"]
  p1["ToggleGroupContext.Provider"] --> c
  c --> u0["ToggleGroup · @spark-ui/components"]
```

**Components built on ToggleGroup**

- [ToggleGroup · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-togglegroup.md)

## Similarity

```mermaid
quadrantChart
    title ToggleGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToggleGroup · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    ToggleGroup · spark-ui/components: [0.62, 0.48]
    DateRangeField: [0.57, 0.29]
    ContextMenuGroup: [0.53, 0.29]
    ContextMenuRadioGroup: [0.53, 0.29]
    DropdownMenuGroup: [0.53, 0.31]
    DropdownMenuRadioGroup: [0.53, 0.31]
    MenubarGroup: [0.53, 0.28]
    MenubarRadioGroup: [0.53, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToggleGroup · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-togglegroup.md) | @spark-ui/components | React | 81.8 | Both can appear only sometimes, and have a group that can show content. | Not found in either: what it is for. |
| [DateRangeField](../rhodist-pilot-bits-ui/bits-ui-daterangefield.md) | bits-ui | Svelte | 70.6 | Both can appear only sometimes, and have a group that can show content. | Only DateRangeField has room for content in a group and room for content. Not found in this one: what it is for. |
| [ContextMenuGroup](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenugroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a group that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [ContextMenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuradiogroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a group that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [DropdownMenuGroup](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenugroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both have a group that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [DropdownMenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuradiogroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both have a group that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [MenubarGroup](../rhodist-pilot-primitives/radix-ui-react-menubar-menubargroup.md) | @radix-ui/react-menubar | React | 69.8 | Both have a group that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [MenubarRadioGroup](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarradiogroup.md) | @radix-ui/react-menubar | React | 69.8 | Both have a group that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
