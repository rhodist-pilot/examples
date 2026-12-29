---
name: WaCodeHighlighter
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/code-highlighter/code-highlighter.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 73.78
findings:
  - changelog
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - loading state handling
  - no known vulnerabilities
  - semantic elements
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# WaCodeHighlighter

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaCodeHighlighter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["WaCodeHighlighter"]{0.7500, 1.0000, 0.8333, 0.5000, 0.7000, 0.1667, 0.9167, 0.5000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 208.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 41.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 150.5 KB of code from outside its repository, mostly from microlighter, @floating-ui/core, @floating-ui/dom. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: code, label, language. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaCodeHighlighter
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaCodeHighlighter: [0.93, 0.50] radius: 8, color: #1a7f37
    WaScroller: [0.57, 0.56]
    ToastViewport: [0.40, 0.56]
    Accordion.ItemContent: [0.40, 0.59]
    AccordionPanel: [0.40, 0.57]
    A11yToast: [0.32, 0.23]
    ToastProvider: [0.32, 0.58]
    A11ySkeleton: [0.32, 0.23]
    WaAccordionItem: [0.30, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaScroller](awesome-me-webawesome-wascroller.md) | @awesome.me/webawesome | Lit | 77.3 | Both are regions. Both can appear only sometimes, and have a region that can respond to keys, take focus and carry a label. | Only this one has text in a region. Only WaScroller can be hidden, and has a region that can scroll and show content. |
| [ToastViewport](../mui-base-ui/base-ui-react-toastviewport.md) | @base-ui/react | React | 77.4 | Both are regions. Both can appear only sometimes, and have a region that can respond to keys, take focus and carry a label. | Only this one has text in a region. Only ToastViewport has a region that can react to focus, react to hover and be pressed. |
| [Accordion.ItemContent](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemcontent.md) | @spark-ui/components | React | 79.3 | Both are regions. Both can appear only sometimes, and have a region that can carry a label. | Only this one has a region that can respond to keys and take focus, and has text in a region. Only Accordion.ItemContent has a region that can show content. |
| [AccordionPanel](../mui-base-ui/base-ui-react-accordionpanel.md) | @base-ui/react | React | 78.0 | Both are regions. Both can appear only sometimes, and have a region that can carry a label. | Only this one has a region that can respond to keys and take focus, and has text in a region. Only AccordionPanel has a region that can show content. |
| [A11yToast](../rhodist-pilot-spark-web/spark-a11ytoast.md) | spark | React | 57.5 | Both are regions. Both have a region that can respond to keys, take focus and carry a label, and have text in a region. | Only A11yToast has a region that can react to focus, react to hover and be pressed. |
| [ToastProvider](../rhodist-pilot-spark-web/spark-ui-components-toastprovider.md) | @spark-ui/components | React | 78.6 | Both are regions. Both can appear only sometimes, and have a region that can respond to keys, take focus and carry a label. | Only this one has text in a region. Only ToastProvider has a region that can react to focus, react to hover and be pressed. |
| [A11ySkeleton](../rhodist-pilot-spark-web/spark-a11yskeleton.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, and have text in a region and a region. | Only this one has a region that can respond to keys, take focus and carry a label. Only A11ySkeleton can be hidden, and has text that can show content. |
| [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) | @awesome.me/webawesome | Lit | 77.2 | Both are regions. Both can respond to keys, take focus and appear only sometimes, and have a region that can carry a label. | Only this one has a region that can respond to keys and take focus, and has text in a region. Only WaAccordionItem has a button that can control another part and open and close, and has a region that can show content. |
