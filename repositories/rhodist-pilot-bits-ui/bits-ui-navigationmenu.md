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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: child, children, id, ref. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 85.7 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
