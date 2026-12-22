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
rhodist version: source-28849daf2d67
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

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 126. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 616 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the 9 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 107093 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 22.4 KB of code from outside its repository, most of it from use-sync-external-store, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 13739 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
