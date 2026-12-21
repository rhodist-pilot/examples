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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 207994 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 41670 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 150.5 KB of code from outside its repository, most of it from microlighter, @floating-ui/core, @floating-ui/dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: code, label, language. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
