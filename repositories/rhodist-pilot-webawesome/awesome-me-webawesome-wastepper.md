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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 165756 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 33590 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: active, label. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaStepper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaStepper: [0.93, 0.50] radius: 8, color: #1a7f37
    Breadcrumb · naive-ui: [0.43, 0.50]
    Breadcrumb · spark-ui/components: [0.41, 0.52]
    Breadcrumb · antd: [0.32, 0.56]
    WaBreadcrumb: [0.31, 0.45]
    NavigationMenu · bits-ui: [0.31, 0.44]
    Pagination: [0.30, 0.60]
    ProgressTracker: [0.30, 0.66]
    NavigationMenu · radix-ui/react-navigation-menu: [0.29, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Breadcrumb · naive-ui](../rhodist-pilot-naive-ui/naive-ui-breadcrumb.md) | naive-ui | Vue | 76.0 | Both are navigations. Both have a navigation that can carry a label, have a list that can show content, and have a list in a navigation and room for content in a list. | Only this one has a navigation that can be pressed, and has a group that can be pressed and carry a label. |
| [Breadcrumb · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb.md) | @spark-ui/components | React | 77.4 | Both are navigations. Both have a navigation that can carry a label, have a list that can show content, and have a list in a navigation. | Only this one has a navigation that can be pressed, and has a group that can be pressed and carry a label. |
| [Breadcrumb · antd](../rhodist-pilot-ant-design/antd-breadcrumb.md) | antd | React | 79.8 | Both are navigations. Both have a list that can show content, have text that can show content, and have a list in a navigation and room for content in a list. | Only this one has a navigation that can be pressed and carry a label, and has a group that can be pressed. Only Breadcrumb · antd has a list item that can show content, and has room for content in a list item and text in a list item. |
| [WaBreadcrumb](awesome-me-webawesome-wabreadcrumb.md) | @awesome.me/webawesome | Lit | 73.0 | Both are navigations. Both have a navigation that can carry a label, and have text that can show content. | Only this one has a navigation that can be pressed, and has a group that can be pressed and carry a label. Only WaBreadcrumb has a navigation that can show content, has text that can be hidden, and has room for content in a navigation. |
| [NavigationMenu · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenu.md) | bits-ui | Svelte | 72.4 | Both are navigations. Both can appear only sometimes and show content, and have a navigation that can carry a label. | Only this one has a navigation that can be pressed, and has a group that can be pressed and carry a label. Only NavigationMenu · bits-ui has a navigation that can show content, and has room for content in a navigation and room for content. |
| [Pagination](../rhodist-pilot-spark-web/spark-ui-components-pagination.md) | @spark-ui/components | React | 82.1 | Both are navigations. Both have a list that can show content, and have a list in a navigation, room for content in a list and a navigation. | Only this one has a navigation that can be pressed and carry a label, and has a group that can be pressed. |
| [ProgressTracker](../rhodist-pilot-spark-web/spark-ui-components-progresstracker.md) | @spark-ui/components | React | 85.7 | Both are navigations. Both have a list that can show content, and have a list in a navigation, room for content in a list and a navigation. | Only this one has a navigation that can be pressed and carry a label, and has a group that can be pressed. |
| [NavigationMenu · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenu.md) | @radix-ui/react-navigation-menu | React | 76.9 | Both are navigations. Both can show content, and have a navigation that can carry a label. | Only this one has a navigation that can be pressed, and has a group that can be pressed and carry a label. Only NavigationMenu · @radix-ui/react-navigation-menu can appear elsewhere on the page, and has a navigation that can show content. |
