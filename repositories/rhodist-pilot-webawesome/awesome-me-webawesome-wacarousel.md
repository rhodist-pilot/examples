---
name: WaCarousel
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/carousel/carousel.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 71.12
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - interaction tests
  - loading state handling
  - no known vulnerabilities
  - semantic elements
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# WaCarousel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaCarousel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaCarousel"]{0.9732, 1.0000, 0.9833, 0.2338, 0.5385, 0.1667, 0.7611, 0.5000, 0.5000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 160567 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 32141 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: currentSlide, slides. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 530 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title WaCarousel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaCarousel: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yAlertDialog: [0.40, 0.31]
    A11yDrawer: [0.40, 0.31]
    WaAccordionItem: [0.40, 0.60]
    A11yTabs: [0.39, 0.22]
    A11yPopover: [0.36, 0.31]
    A11yCollapsible: [0.35, 0.31]
    OneSlidePerMove: [0.35, 0.38]
    TwoSlidesPerPage: [0.35, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yAlertDialog](../rhodist-pilot-spark-web/spark-a11yalertdialog.md) | spark | React | 59.7 | Both are regions. Both can show that it is busy and control another part, and have a button that can be disabled and show content. | Only this one has a tab list that can control another part, and has a tab that can take focus and be pressed. Only A11yAlertDialog can carry a description, has text that can control another part, and has a button that can announce changes. |
| [A11yDrawer](../rhodist-pilot-spark-web/spark-a11ydrawer.md) | spark | React | 59.7 | Both are regions. Both can show that it is busy and control another part, and have a button that can be disabled and show content. | Only this one has a tab list that can control another part, and has a tab that can take focus and be pressed. Only A11yDrawer can carry a description, has text that can control another part, and has a button that can announce changes. |
| [WaAccordionItem](awesome-me-webawesome-waaccordionitem.md) | @awesome.me/webawesome | Lit | 77.2 | Both are regions. Both have a region that can carry a label, and have a button that can control another part, be disabled and show content. | Only this one has a tab list that can control another part, and has a tab that can carry a label and respond to keys. Only WaAccordionItem has a button that can open and close, and has a button in a heading and a heading. |
| [A11yTabs](../rhodist-pilot-spark-web/spark-a11ytabs.md) | spark | React | 54.6 | Both are regions. Both can show that it is busy and control another part, and have a tab that can be pressed and be selected. | Only this one has a tab list that can control another part, and has a tab that can carry a label and respond to keys. Only A11yTabs has a tab that can react to focus and control another part, and has a tab panel that can be hidden. |
| [A11yPopover](../rhodist-pilot-spark-web/spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both can show that it is busy, and have a button that can be disabled, show content and be pressed. | Only this one has a tab list that can control another part, and has a tab that can respond to keys and take focus. Only A11yPopover can be hidden, has a button that can announce changes, and has a status in a button. |
| [A11yCollapsible](../rhodist-pilot-spark-web/spark-a11ycollapsible.md) | spark | React | 59.7 | Both are regions. Both can show that it is busy, and have a button that can control another part, be disabled and show content. | Only this one has a tab list that can control another part, and has a tab that can carry a label and respond to keys. Only A11yCollapsible can be hidden, and has a button that can open and close and announce changes. |
| [OneSlidePerMove](../rhodist-pilot-spark-web/spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both can show that it is busy, and have a button that can carry a label, be disabled and show content. | Only this one has a tab list that can control another part, and has a tab that can carry a label and respond to keys. Only OneSlidePerMove can be hidden, has a button that can announce changes, and has a status in a button. |
| [TwoSlidesPerPage](../rhodist-pilot-spark-web/spark-twoslidesperpage.md) | spark | React | 64.0 | Both are regions. Both can show that it is busy, and have a button that can carry a label, be disabled and show content. | Only this one has a tab list that can control another part, and has a tab that can carry a label and respond to keys. Only TwoSlidesPerPage can be hidden, has a button that can announce changes, and has a status in a button. |
