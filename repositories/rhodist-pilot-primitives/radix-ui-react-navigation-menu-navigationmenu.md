---
name: NavigationMenu
repository: rhodist-pilot/primitives
source: packages/react/navigation-menu/src/navigation-menu.tsx
framework: React
written or installed: written
owner: none
score: 78.2
findings:
  - component description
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
rhodist version: source-104857db1256
---

# NavigationMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["NavigationMenu"]{1.0000, 1.0000, 0.8929, 0.1667, 0.7692, 0.5000, 0.6333, 1.0000, 1.0000, 0.6667, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: value, defaultValue, onValueChange, dir, orientation, \_\_scopeNavigationMenu. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 34.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **File size.** The component is 1118 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 26 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `navigation-menu.tsx:771`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
    NavigationMenu · bits-ui: [0.66, 0.40]
    WaBreadcrumb: [0.53, 0.41]
    Breadcrumb: [0.44, 0.50]
    DismissibleNavigationDrawer: [0.43, 0.55]
    ModalNavigationDrawer: [0.43, 0.55]
    NavigationRail: [0.43, 0.67]
    PermanentNavigationDrawer: [0.43, 0.68]
    SparkDismissibleNavigationDrawer: [0.43, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenu · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenu.md) | bits-ui | Svelte | 72.4 | Both are navigations. Both have a navigation that can carry a label and show content. | Only this one can appear elsewhere on the page. Only NavigationMenu · bits-ui can appear only sometimes, and has room for content in a navigation and room for content. |
| [WaBreadcrumb](../rhodist-pilot-webawesome/awesome-me-webawesome-wabreadcrumb.md) | @awesome.me/webawesome | Lit | 73.0 | Both are navigations. Both have a navigation that can carry a label and show content. | Only this one can appear elsewhere on the page. Only WaBreadcrumb has text that can be hidden and show content, and has room for content in a navigation. |
| [Breadcrumb](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb.md) | @spark-ui/components | React | 78.2 | Both are navigations. Both can show content, and have a navigation that can carry a label. | Only this one can appear elsewhere on the page, and has a navigation that can show content. Only Breadcrumb has a list that can show content, and has a list in a navigation. |
| [DismissibleNavigationDrawer](../rhodist-pilot-spark-android/spark-dismissiblenavigationdrawer.md) | spark | Jetpack Compose | 81.4 | Both are navigations. Both have a navigation that can show content. | Only this one can appear elsewhere on the page, and has a navigation that can carry a label. Only DismissibleNavigationDrawer has room for content in a navigation. |
| [ModalNavigationDrawer](../rhodist-pilot-spark-android/spark-modalnavigationdrawer.md) | spark | Jetpack Compose | 81.4 | Both are navigations. Both have a navigation that can show content. | Only this one can appear elsewhere on the page, and has a navigation that can carry a label. Only ModalNavigationDrawer has room for content in a navigation. |
| [NavigationRail](../rhodist-pilot-spark-android/spark-navigationrail.md) | spark | Jetpack Compose | 88.2 | Both are navigations. Both have a navigation that can show content. | Only this one can appear elsewhere on the page, and has a navigation that can carry a label. Only NavigationRail has room for content in a navigation. |
| [PermanentNavigationDrawer](../rhodist-pilot-spark-android/spark-permanentnavigationdrawer.md) | spark | Jetpack Compose | 89.0 | Both are navigations. Both have a navigation that can show content. | Only this one can appear elsewhere on the page, and has a navigation that can carry a label. Only PermanentNavigationDrawer has room for content in a navigation. |
| [SparkDismissibleNavigationDrawer](../rhodist-pilot-spark-android/spark-sparkdismissiblenavigationdrawer.md) | spark | Jetpack Compose | 75.5 | Both are navigations. Both have a navigation that can show content. | Only this one can appear elsewhere on the page, and has a navigation that can carry a label. Only SparkDismissibleNavigationDrawer has room for content in a navigation. |
