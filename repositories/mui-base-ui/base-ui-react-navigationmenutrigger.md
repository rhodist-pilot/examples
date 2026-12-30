---
name: NavigationMenuTrigger
repository: mui/base-ui
source: navigation-menu/trigger/NavigationMenuTrigger.mjs
framework: React
written or installed: installed
author: MUI Team
score: 87.24
findings:
  - composed content
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - loading state handling
  - null tolerance
  - simple functions
  - small files
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NavigationMenuTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["NavigationMenuTrigger"]{1.0000, 1.0000, 0.9000, 1.0000, 0.8572, 0.5789, 1.0000, 0.2000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 126 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 616 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 9 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 107.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 22.4 KB of code from outside its repository, mostly from use-sync-external-store, @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 13.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositeItem"] --> c["NavigationMenuTrigger"]
  p1["FocusGuard"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NavigationMenuTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Portal: [0.58, 0.17]
    Dialog.Portal: [0.58, 0.17]
    DialogPortal: [0.58, 0.53]
    Drawer.Portal: [0.58, 0.17]
    ComboboxPortal: [0.57, 0.52]
    FloatingPortal: [0.57, 0.23]
    Menu.Portal: [0.57, 0.36]
    MenuPortal: [0.57, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Portal](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-portal.md) | @spark-ui/components | React | 67.6 | Both have text that can control another part, take focus, be hidden and show content. | Only this one has a button. Only AlertDialog.Portal can appear elsewhere on the page. Not found in AlertDialog.Portal: what it is for. |
| [Dialog.Portal](../rhodist-pilot-spark-web/spark-ui-components-dialog-portal.md) | @spark-ui/components | React | 67.6 | Both have text that can control another part, take focus, be hidden and show content. | Only this one has a button. Only Dialog.Portal can appear elsewhere on the page. Not found in Dialog.Portal: what it is for. |
| [DialogPortal](base-ui-react-dialogportal.md) | @base-ui/react | React | 89.3 | Both have text that can control another part, take focus, be hidden and show content. | Only this one has a button. Only DialogPortal can appear elsewhere on the page. Not found in DialogPortal: what it is for. |
| [Drawer.Portal](../rhodist-pilot-spark-web/spark-ui-components-drawer-portal.md) | @spark-ui/components | React | 67.6 | Both have text that can control another part, take focus, be hidden and show content. | Only this one has a button. Only Drawer.Portal can appear elsewhere on the page. Not found in Drawer.Portal: what it is for. |
| [ComboboxPortal](base-ui-react-comboboxportal.md) | @base-ui/react | React | 88.6 | Both have text that can control another part, take focus, be hidden and show content. | Only this one has a button. Only ComboboxPortal can appear elsewhere on the page, and has room for content. Not found in ComboboxPortal: what it is for. |
| [FloatingPortal](base-ui-react-floatingportal.md) | @base-ui/react | React | 71.0 | Both have text that can control another part, take focus, be hidden and show content. | Only this one has a button. Only FloatingPortal can appear elsewhere on the page, and has room for content. Not found in FloatingPortal: what it is for. |
| [Menu.Portal](../rhodist-pilot-spark-web/spark-ui-components-menu-portal.md) | @spark-ui/components | React | 79.0 | Both have text that can control another part, take focus, be hidden and show content. | Only this one has a button. Only Menu.Portal can appear elsewhere on the page, and has room for content. Not found in Menu.Portal: what it is for. |
| [MenuPortal](base-ui-react-menuportal.md) | @base-ui/react | React | 88.6 | Both have text that can control another part, take focus, be hidden and show content. | Only this one has a button. Only MenuPortal can appear elsewhere on the page, and has room for content. Not found in MenuPortal: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
