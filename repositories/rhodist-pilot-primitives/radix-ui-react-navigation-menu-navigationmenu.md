---
name: NavigationMenu
repository: rhodist-pilot/primitives
source: packages/react/navigation-menu/src/navigation-menu.tsx
framework: React
written or installed: written
owner: none
score: 76.91
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.4.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NavigationMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["NavigationMenu"]{1.0000, 1.0000, 0.8929, 0.1667, 0.7692, 0.5000, 0.6333, 1.0000, 1.0000, 0.6667, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, defaultValue, onValueChange, dir, orientation, \_\_scopeNavigationMenu. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 34892 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **File size.** The component is 1118 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 26. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `navigation-menu.tsx:771`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NavigationMenuProvider"] --> c["NavigationMenu"]
  p1["Primitive.nav"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NavigationMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenu · radix-ui/react-navigation-menu: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenu · bits-ui: [0.66, 0.43]
    WaBreadcrumb: [0.53, 0.44]
    Breadcrumb: [0.44, 0.51]
    DismissibleNavigationDrawer: [0.43, 0.57]
    ModalNavigationDrawer: [0.43, 0.57]
    NavigationRail: [0.43, 0.69]
    PermanentNavigationDrawer: [0.43, 0.70]
    SparkDismissibleNavigationDrawer: [0.43, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenu · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenu.md) | bits-ui | Svelte | 72.4 | Both are navigations. Both have a navigation that can carry a label and show content. | Only this one can appear elsewhere on the page. Only NavigationMenu · bits-ui can appear only sometimes, and has room for content in a navigation and room for content. |
| [WaBreadcrumb](../rhodist-pilot-webawesome/awesome-me-webawesome-wabreadcrumb.md) | @awesome.me/webawesome | Lit | 73.0 | Both are navigations. Both have a navigation that can carry a label and show content. | Only this one can appear elsewhere on the page. Only WaBreadcrumb has text that can be hidden and show content, and has room for content in a navigation. |
| [Breadcrumb](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb.md) | @spark-ui/components | React | 77.4 | Both are navigations. Both can show content, and have a navigation that can carry a label. | Only this one can appear elsewhere on the page, and has a navigation that can show content. Only Breadcrumb has a list that can show content, and has a list in a navigation. |
| [DismissibleNavigationDrawer](../rhodist-pilot-spark-android/spark-dismissiblenavigationdrawer.md) | spark | Jetpack Compose | 81.4 | Both are navigations. Both have a navigation that can show content. | Only this one can appear elsewhere on the page, and has a navigation that can carry a label. Only DismissibleNavigationDrawer has room for content in a navigation. |
| [ModalNavigationDrawer](../rhodist-pilot-spark-android/spark-modalnavigationdrawer.md) | spark | Jetpack Compose | 81.4 | Both are navigations. Both have a navigation that can show content. | Only this one can appear elsewhere on the page, and has a navigation that can carry a label. Only ModalNavigationDrawer has room for content in a navigation. |
| [NavigationRail](../rhodist-pilot-spark-android/spark-navigationrail.md) | spark | Jetpack Compose | 88.2 | Both are navigations. Both have a navigation that can show content. | Only this one can appear elsewhere on the page, and has a navigation that can carry a label. Only NavigationRail has room for content in a navigation. |
| [PermanentNavigationDrawer](../rhodist-pilot-spark-android/spark-permanentnavigationdrawer.md) | spark | Jetpack Compose | 89.0 | Both are navigations. Both have a navigation that can show content. | Only this one can appear elsewhere on the page, and has a navigation that can carry a label. Only PermanentNavigationDrawer has room for content in a navigation. |
| [SparkDismissibleNavigationDrawer](../rhodist-pilot-spark-android/spark-sparkdismissiblenavigationdrawer.md) | spark | Jetpack Compose | 75.5 | Both are navigations. Both have a navigation that can show content. | Only this one can appear elsewhere on the page, and has a navigation that can carry a label. Only SparkDismissibleNavigationDrawer has room for content in a navigation. |
