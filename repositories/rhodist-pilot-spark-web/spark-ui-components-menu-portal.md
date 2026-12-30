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
rhodist version: source-253f0ffe9790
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

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 742.9 KB of code from outside its repository, mostly from @base-ui/react, @base-ui/utils, @floating-ui/core. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
