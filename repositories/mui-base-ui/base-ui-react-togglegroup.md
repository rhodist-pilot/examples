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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 38786 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 5539 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
