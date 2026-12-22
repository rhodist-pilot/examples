---
name: ToggleGroup
repository: rhodist-pilot/spark-web
source: packages/components/src/toggle-group/ToggleGroup.tsx
framework: React
written or installed: written
owner: none
score: 81.82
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
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ToggleGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToggleGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ToggleGroup"]{1.0000, 0.9167, 0.7188, 0.8000, 0.1667, 0.9167, 0.8819, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, children, className. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseToggleGroup"] --> c["ToggleGroup"]
```

## Similarity

```mermaid
quadrantChart
    title ToggleGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToggleGroup · spark-ui/components: [0.93, 0.50] radius: 8, color: #1a7f37
    ToggleGroup · base-ui/react: [0.62, 0.52]
    DateRangeField: [0.57, 0.31]
    ContextMenuGroup: [0.53, 0.31]
    ContextMenuRadioGroup: [0.53, 0.31]
    DropdownMenuGroup: [0.53, 0.33]
    DropdownMenuRadioGroup: [0.53, 0.33]
    MenubarGroup: [0.53, 0.30]
    MenubarRadioGroup: [0.53, 0.30]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToggleGroup · @base-ui/react](../mui-base-ui/base-ui-react-togglegroup.md) | @base-ui/react | React | 83.1 | Both can appear only sometimes, and have a group that can show content. | Not found in either: what it is for. |
| [DateRangeField](../rhodist-pilot-bits-ui/bits-ui-daterangefield.md) | bits-ui | Svelte | 70.6 | Both can appear only sometimes, and have a group that can show content. | Only DateRangeField has room for content in a group and room for content. Not found in this one: what it is for. |
| [ContextMenuGroup](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenugroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a group that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [ContextMenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuradiogroup.md) | @radix-ui/react-context-menu | React | 70.7 | Both have a group that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [DropdownMenuGroup](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenugroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both have a group that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [DropdownMenuRadioGroup](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuradiogroup.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both have a group that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [MenubarGroup](../rhodist-pilot-primitives/radix-ui-react-menubar-menubargroup.md) | @radix-ui/react-menubar | React | 69.8 | Both have a group that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [MenubarRadioGroup](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarradiogroup.md) | @radix-ui/react-menubar | React | 69.8 | Both have a group that can show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
