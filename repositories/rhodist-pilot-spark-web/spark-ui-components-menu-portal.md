---
name: Menu.Portal
repository: rhodist-pilot/spark-web
source: packages/components/src/menu/MenuPortal.tsx
framework: React
written or installed: written
owner: none
score: 78.99
findings:
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Menu.Portal

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menu.Portal
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Menu.Portal"]{1.0000, 0.8000, 0.7500, 0.7400, 0.1667, 0.9167, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 742.9 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, @floating-ui/core. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseMenu.Portal"] --> c["Menu.Portal"]
  c --> u0["A11yMenu"]
```

**Components built on Menu.Portal**

- [A11yMenu](spark-a11ymenu.md)

## Similarity

```mermaid
quadrantChart
    title Menu.Portal
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menu.Portal: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxPortal: [0.72, 0.66]
    FloatingPortal: [0.72, 0.37]
    MenuPortal: [0.72, 0.66]
    NavigationMenuPortal: [0.72, 0.66]
    PopoverPortal: [0.72, 0.66]
    SelectPortal: [0.72, 0.63]
    AlertDialog.Portal: [0.67, 0.31]
    Dialog.Portal: [0.67, 0.31]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md) | @base-ui/react | React | 88.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [FloatingPortal](../mui-base-ui/base-ui-react-floatingportal.md) | @base-ui/react | React | 71.0 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md) | @base-ui/react | React | 88.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md) | @base-ui/react | React | 88.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md) | @base-ui/react | React | 88.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [SelectPortal](../mui-base-ui/base-ui-react-selectportal.md) | @base-ui/react | React | 86.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [AlertDialog.Portal](spark-ui-components-alertdialog-portal.md) | @spark-ui/components | React | 67.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Only this one has room for content. Not found in either: what it is for. |
| [Dialog.Portal](spark-ui-components-dialog-portal.md) | @spark-ui/components | React | 67.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Only this one has room for content. Not found in either: what it is for. |
