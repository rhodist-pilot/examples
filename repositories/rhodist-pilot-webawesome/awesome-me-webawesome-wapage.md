---
name: WaPage
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/page/page.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 63.74
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - few todos
  - import hygiene
  - input defaults
  - interaction tests
  - keyboard operability
  - no known vulnerabilities
  - null tolerance
  - semantic elements
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - translatable text
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# WaPage

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaPage
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaPage"]{0.6538, 1.0000, 0.9762, 0.2857, 0.3077, 0.1667, 0.8592, 0.5000, 0.0000, 0.8571, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 213427 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 41339 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 357 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `page.ts:48`: Catch parameter 'e' is caught but never used.

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaPage
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaPage: [0.93, 0.50] radius: 8, color: #1a7f37
    MobileLink: [0.55, 0.59]
    Link · naive-ui: [0.50, 0.72]
    Link · next: [0.49, 0.70]
    RouterLink: [0.48, 0.77]
    Breadcrumb.Link: [0.46, 0.76]
    TextLink: [0.45, 0.83]
    Anchor.Link: [0.42, 0.71]
    HoverCardTrigger: [0.41, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a navigation that can work in a form and show content. |
| [Link · naive-ui](../rhodist-pilot-naive-ui/naive-ui-link.md) | naive-ui | Vue | 76.7 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a navigation that can work in a form and show content. Only Link · naive-ui has a link that can carry a label. |
| [Link · next](../vercel-next-js/next-link.md) | next | React | 75.7 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a navigation that can work in a form and show content. Only Link · next can appear only sometimes, and has a link that can react to hover. |
| [RouterLink](../vuejs-router/vue-router-routerlink.md) | vue-router | Vue | 79.7 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a navigation that can work in a form and show content. Only RouterLink can appear only sometimes, and has a link that can mark the current item. |
| [Breadcrumb.Link](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-link.md) | @spark-ui/components | React | 79.4 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only this one has a navigation that can work in a form, and has a link that can be pressed. |
| [TextLink](../rhodist-pilot-spark-web/spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only this one has a navigation that can work in a form and show content, and has a link that can be pressed. |
| [Anchor.Link](../rhodist-pilot-ant-design/antd-anchor-link.md) | antd | React | 76.5 | Both are links. Both have a link that can be pressed, show content and go somewhere. | Only this one has a navigation that can work in a form and show content, and has room for content in a link. Only Anchor.Link can appear only sometimes, and has a link that can carry a label and open somewhere else. |
| [HoverCardTrigger](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardtrigger.md) | @radix-ui/react-hover-card | React | 69.0 | Both are links. Both have a link that can be pressed, show content and go somewhere. | Only this one has a navigation that can work in a form and show content, and has room for content in a link. Only HoverCardTrigger can appear only sometimes, and has a link that can react to focus and react to hover. |
