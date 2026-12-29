---
name: NavigationMenuViewport
repository: mui/base-ui
source: navigation-menu/viewport/NavigationMenuViewport.mjs
framework: React
written or installed: installed
author: MUI Team
score: 78.5
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NavigationMenuViewport

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuViewport
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["NavigationMenuViewport"]{1.0000, 0.8333, 0.3429, 0.8572, 0.9167, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 28.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 17.9 KB of code from outside its repository, mostly from use-sync-external-store, @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `NavigationMenuViewport.mjs:63`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `NavigationMenuViewport.mjs:64`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `NavigationMenuViewport.mjs:65`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["FocusGuard"] --> c["NavigationMenuViewport"]
  p1["Guards"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NavigationMenuViewport
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuViewport: [0.93, 0.50] radius: 8, color: #1a7f37
    FocusGuard: [0.47, 0.46]
    NavigationMenuTrigger: [0.38, 0.65]
    AlertDialog.Portal: [0.35, 0.32]
    ComboboxPortal: [0.35, 0.67]
    Dialog.Portal: [0.35, 0.32]
    DialogPortal: [0.35, 0.68]
    Drawer.Portal: [0.35, 0.32]
    FloatingPortal: [0.35, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FocusGuard](base-ui-react-focusguard.md) | @base-ui/react | React | 76.0 | Both have text that can take focus, be hidden and show content. | Only this one can react to focus and appear only sometimes. Not found in this one: what it is for. |
| [NavigationMenuTrigger](base-ui-react-navigationmenutrigger.md) | @base-ui/react | React | 87.2 | Both can appear only sometimes, and have text that can take focus, be hidden and show content. | Only this one can react to focus. Only NavigationMenuTrigger has text that can control another part. Not found in this one: what it is for. |
| [AlertDialog.Portal](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-portal.md) | @spark-ui/components | React | 67.6 | Both can appear only sometimes, and have text that can take focus, be hidden and show content. | Only this one can react to focus. Only AlertDialog.Portal can appear elsewhere on the page, and has text that can control another part. Not found in either: what it is for. |
| [ComboboxPortal](base-ui-react-comboboxportal.md) | @base-ui/react | React | 88.6 | Both can appear only sometimes, and have text that can take focus, be hidden and show content. | Only this one can react to focus. Only ComboboxPortal can appear elsewhere on the page, and has text that can control another part. Not found in either: what it is for. |
| [Dialog.Portal](../rhodist-pilot-spark-web/spark-ui-components-dialog-portal.md) | @spark-ui/components | React | 67.6 | Both can appear only sometimes, and have text that can take focus, be hidden and show content. | Only this one can react to focus. Only Dialog.Portal can appear elsewhere on the page, and has text that can control another part. Not found in either: what it is for. |
| [DialogPortal](base-ui-react-dialogportal.md) | @base-ui/react | React | 89.3 | Both can appear only sometimes, and have text that can take focus, be hidden and show content. | Only this one can react to focus. Only DialogPortal can appear elsewhere on the page, and has text that can control another part. Not found in either: what it is for. |
| [Drawer.Portal](../rhodist-pilot-spark-web/spark-ui-components-drawer-portal.md) | @spark-ui/components | React | 67.6 | Both can appear only sometimes, and have text that can take focus, be hidden and show content. | Only this one can react to focus. Only Drawer.Portal can appear elsewhere on the page, and has text that can control another part. Not found in either: what it is for. |
| [FloatingPortal](base-ui-react-floatingportal.md) | @base-ui/react | React | 71.0 | Both can appear only sometimes, and have text that can take focus, be hidden and show content. | Only this one can react to focus. Only FloatingPortal can appear elsewhere on the page, and has text that can control another part. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
