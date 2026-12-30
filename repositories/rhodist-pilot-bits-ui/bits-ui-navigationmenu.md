---
name: NavigationMenu
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/navigation-menu/components/navigation-menu.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 72.43
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NavigationMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NavigationMenu"]{1.0000, 1.0000, 0.7667, 0.2429, 0.0000, 0.7857, 0.9167, 1.0000, 0.6000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: child, children, id, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 85.7 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NavigationMenu"] --> u0["SsrIdsTest"]
```

**Components built on NavigationMenu**

- [SsrIdsTest](bits-ui-ssridstest.md)

## Similarity

```mermaid
quadrantChart
    title NavigationMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenu · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenu · radix-ui/react-navigation-menu: [0.66, 0.60]
    WaBreadcrumb: [0.58, 0.51]
    DismissibleNavigationDrawer: [0.49, 0.65]
    ModalNavigationDrawer: [0.49, 0.65]
    NavigationRail: [0.49, 0.76]
    PermanentNavigationDrawer: [0.49, 0.78]
    SparkDismissibleNavigationDrawer: [0.49, 0.55]
    SparkModalNavigationDrawer: [0.49, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenu · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenu.md) | @radix-ui/react-navigation-menu | React | 78.2 | Both are navigations. Both have a navigation that can carry a label and show content. | Only this one can appear only sometimes, and has room for content in a navigation and room for content. Only NavigationMenu · @radix-ui/react-navigation-menu can appear elsewhere on the page. |
| [WaBreadcrumb](../rhodist-pilot-webawesome/awesome-me-webawesome-wabreadcrumb.md) | @awesome.me/webawesome | Lit | 73.0 | Both are navigations. Both have a navigation that can carry a label and show content, and have room for content in a navigation. | Only this one can appear only sometimes, and has room for content. Only WaBreadcrumb has text that can be hidden and show content, and has room for content in text. |
| [DismissibleNavigationDrawer](../rhodist-pilot-spark-android/spark-dismissiblenavigationdrawer.md) | spark | Jetpack Compose | 81.4 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | Only this one can appear only sometimes, has a navigation that can carry a label, and has room for content. |
| [ModalNavigationDrawer](../rhodist-pilot-spark-android/spark-modalnavigationdrawer.md) | spark | Jetpack Compose | 81.4 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | Only this one can appear only sometimes, has a navigation that can carry a label, and has room for content. |
| [NavigationRail](../rhodist-pilot-spark-android/spark-navigationrail.md) | spark | Jetpack Compose | 88.2 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | Only this one can appear only sometimes, has a navigation that can carry a label, and has room for content. |
| [PermanentNavigationDrawer](../rhodist-pilot-spark-android/spark-permanentnavigationdrawer.md) | spark | Jetpack Compose | 89.0 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | Only this one can appear only sometimes, has a navigation that can carry a label, and has room for content. |
| [SparkDismissibleNavigationDrawer](../rhodist-pilot-spark-android/spark-sparkdismissiblenavigationdrawer.md) | spark | Jetpack Compose | 75.5 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | Only this one can appear only sometimes, has a navigation that can carry a label, and has room for content. |
| [SparkModalNavigationDrawer](../rhodist-pilot-spark-android/spark-sparkmodalnavigationdrawer.md) | spark | Jetpack Compose | 75.5 | Both are navigations. Both have a navigation that can show content, and have room for content in a navigation. | Only this one can appear only sometimes, has a navigation that can carry a label, and has room for content. |
