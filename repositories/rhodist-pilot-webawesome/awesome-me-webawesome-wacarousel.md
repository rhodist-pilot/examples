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
rhodist version: source-104857db1256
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

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 160.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 32.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: currentSlide, slides. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 530 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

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
