---
name: WaScroller
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/scroller/scroller.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 77.34
findings:
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - no known vulnerabilities
  - semantic elements
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaScroller

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaScroller
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaScroller"]{0.8000, 1.0000, 1.0000, 0.2857, 0.7000, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 25.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 6.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaScroller
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaScroller: [0.93, 0.50] radius: 8, color: #1a7f37
    WaCodeHighlighter: [0.57, 0.44]
    Accordion.ItemContent: [0.42, 0.53]
    AccordionPanel: [0.42, 0.51]
    ToastViewport: [0.41, 0.50]
    Card.Type: [0.37, 0.60]
    AlertDialog.Footer: [0.36, 0.50]
    AlertDialog.Header: [0.36, 0.50]
    Carousel: [0.36, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaCodeHighlighter](awesome-me-webawesome-wacodehighlighter.md) | @awesome.me/webawesome | Lit | 73.8 | Both are regions. Both can appear only sometimes, and have a region that can respond to keys, take focus and carry a label. | Only this one can be hidden, and has a region that can scroll and show content. Only WaCodeHighlighter has text in a region. |
| [Accordion.ItemContent](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemcontent.md) | @spark-ui/components | React | 79.3 | Both are regions. Both can appear only sometimes, and have a region that can carry a label and show content. | Only this one has a region that can scroll, respond to keys and take focus. |
| [AccordionPanel](../mui-base-ui/base-ui-react-accordionpanel.md) | @base-ui/react | React | 78.0 | Both are regions. Both can appear only sometimes, and have a region that can carry a label and show content. | Only this one has a region that can scroll, respond to keys and take focus. |
| [ToastViewport](../mui-base-ui/base-ui-react-toastviewport.md) | @base-ui/react | React | 77.4 | Both are regions. Both have a region that can respond to keys, take focus, carry a label and show content. | Only this one has a region that can scroll, and has room for content in a region. Only ToastViewport has a region that can react to focus, react to hover and be pressed. |
| [Card.Type](../rhodist-pilot-spark-web/spark-ui-components-card-type.md) | @spark-ui/components | React | 83.3 | Both are regions. Both can appear only sometimes, have a region that can show content, and have room for content in a region. | Only this one has a region that can scroll, respond to keys and take focus. |
| [AlertDialog.Footer](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | Only this one has a region that can scroll, respond to keys and take focus. |
| [AlertDialog.Header](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content, and have room for content in a region. | Only this one has a region that can scroll, respond to keys and take focus. |
| [Carousel](../rhodist-pilot-spark-web/spark-ui-components-carousel.md) | @spark-ui/components | React | 81.5 | Both are regions. Both have a region that can show content, and have room for content in a region. | Only this one has a region that can scroll, respond to keys and take focus. |
