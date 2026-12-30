---
name: WaStepper
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/stepper/stepper.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 75.9
findings:
  - changelog
  - controlled uncontrolled support
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - keyboard operability
  - loading state handling
  - no known vulnerabilities
  - ssr compatibility
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaStepper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaStepper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaStepper"]{0.8333, 1.0000, 0.8143, 0.5000, 0.8308, 0.1667, 0.9167, 0.5000, 1.0000, 0.5000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 165.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 33.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: active, label. Add a type to each one. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaStepper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaStepper: [0.93, 0.50] radius: 8, color: #1a7f37
    Breadcrumb · naive-ui: [0.43, 0.50]
    Breadcrumb · spark-ui/components: [0.41, 0.54]
    Breadcrumb · antd: [0.32, 0.56]
    WaBreadcrumb: [0.31, 0.45]
    NavigationMenu · bits-ui: [0.31, 0.44]
    Pagination: [0.30, 0.60]
    ProgressTracker: [0.30, 0.66]
    NavigationMenu · radix-ui/react-navigation-menu: [0.29, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Breadcrumb · naive-ui](../rhodist-pilot-naive-ui/naive-ui-breadcrumb.md) | naive-ui | Vue | 76.0 | Both are navigations. Both have a navigation that can carry a label, have a list that can show content, and have a list in a navigation and room for content in a list. | Only this one has a navigation that can be pressed, and has a group that can be pressed and carry a label. |
| [Breadcrumb · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb.md) | @spark-ui/components | React | 78.2 | Both are navigations. Both have a navigation that can carry a label, have a list that can show content, and have a list in a navigation. | Only this one has a navigation that can be pressed, and has a group that can be pressed and carry a label. |
| [Breadcrumb · antd](../rhodist-pilot-ant-design/antd-breadcrumb.md) | antd | React | 79.8 | Both are navigations. Both have a list that can show content, have text that can show content, and have a list in a navigation and room for content in a list. | Only this one has a navigation that can be pressed and carry a label, and has a group that can be pressed. Only Breadcrumb · antd has a list item that can show content, and has room for content in a list item and text in a list item. |
| [WaBreadcrumb](awesome-me-webawesome-wabreadcrumb.md) | @awesome.me/webawesome | Lit | 73.0 | Both are navigations. Both have a navigation that can carry a label, and have text that can show content. | Only this one has a navigation that can be pressed, and has a group that can be pressed and carry a label. Only WaBreadcrumb has a navigation that can show content, has text that can be hidden, and has room for content in a navigation. |
| [NavigationMenu · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenu.md) | bits-ui | Svelte | 72.4 | Both are navigations. Both can appear only sometimes and show content, and have a navigation that can carry a label. | Only this one has a navigation that can be pressed, and has a group that can be pressed and carry a label. Only NavigationMenu · bits-ui has a navigation that can show content, and has room for content in a navigation and room for content. |
| [Pagination](../rhodist-pilot-spark-web/spark-ui-components-pagination.md) | @spark-ui/components | React | 82.1 | Both are navigations. Both have a list that can show content, and have a list in a navigation, room for content in a list and a navigation. | Only this one has a navigation that can be pressed and carry a label, and has a group that can be pressed. |
| [ProgressTracker](../rhodist-pilot-spark-web/spark-ui-components-progresstracker.md) | @spark-ui/components | React | 85.7 | Both are navigations. Both have a list that can show content, and have a list in a navigation, room for content in a list and a navigation. | Only this one has a navigation that can be pressed and carry a label, and has a group that can be pressed. |
| [NavigationMenu · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenu.md) | @radix-ui/react-navigation-menu | React | 78.2 | Both are navigations. Both can show content, and have a navigation that can carry a label. | Only this one has a navigation that can be pressed, and has a group that can be pressed and carry a label. Only NavigationMenu · @radix-ui/react-navigation-menu can appear elsewhere on the page, and has a navigation that can show content. |
