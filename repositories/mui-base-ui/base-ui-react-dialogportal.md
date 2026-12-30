---
name: DialogPortal
repository: mui/base-ui
source: dialog/portal/DialogPortal.mjs
framework: React
written or installed: installed
author: MUI Team
score: 89.26
findings:
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DialogPortal

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DialogPortal
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DialogPortal"]{1.0000, 0.8400, 1.0000, 0.8572, 0.9167, 1.0000, 1.0000, 0.2000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 31.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["DialogPortalContext.Provider"] --> c["DialogPortal"]
  p1["FloatingPortal"] --> c
  p2["InternalBackdrop"] --> c
  c --> u0["AlertDialog.Portal"]
  c --> u1["Dialog.Portal"]
  c --> u2["Drawer.Portal"]
```

**Components built on DialogPortal**

- [AlertDialog.Portal](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-portal.md)
- [Dialog.Portal](../rhodist-pilot-spark-web/spark-ui-components-dialog-portal.md)
- [Drawer.Portal](../rhodist-pilot-spark-web/spark-ui-components-drawer-portal.md)

## Similarity

```mermaid
quadrantChart
    title DialogPortal
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DialogPortal: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Portal: [0.71, 0.14]
    Dialog.Portal: [0.71, 0.14]
    Drawer.Portal: [0.71, 0.14]
    ComboboxPortal: [0.67, 0.49]
    FloatingPortal: [0.67, 0.19]
    Menu.Portal: [0.67, 0.33]
    MenuPortal: [0.67, 0.49]
    NavigationMenuPortal: [0.67, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Portal](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-portal.md) | @spark-ui/components | React | 67.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [Dialog.Portal](../rhodist-pilot-spark-web/spark-ui-components-dialog-portal.md) | @spark-ui/components | React | 67.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [Drawer.Portal](../rhodist-pilot-spark-web/spark-ui-components-drawer-portal.md) | @spark-ui/components | React | 67.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [ComboboxPortal](base-ui-react-comboboxportal.md) | @base-ui/react | React | 88.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Only ComboboxPortal has room for content. Not found in either: what it is for. |
| [FloatingPortal](base-ui-react-floatingportal.md) | @base-ui/react | React | 71.0 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Only FloatingPortal has room for content. Not found in either: what it is for. |
| [Menu.Portal](../rhodist-pilot-spark-web/spark-ui-components-menu-portal.md) | @spark-ui/components | React | 79.0 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Only Menu.Portal has room for content. Not found in either: what it is for. |
| [MenuPortal](base-ui-react-menuportal.md) | @base-ui/react | React | 88.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Only MenuPortal has room for content. Not found in either: what it is for. |
| [NavigationMenuPortal](base-ui-react-navigationmenuportal.md) | @base-ui/react | React | 88.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Only NavigationMenuPortal has room for content. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
