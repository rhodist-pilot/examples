---
name: WaAccordionItem
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/accordion-item/accordion-item.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 77.23
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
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

# WaAccordionItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaAccordionItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaAccordionItem"]{0.9850, 1.0000, 0.8889, 0.1429, 0.8308, 0.1667, 0.9167, 0.5000, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: appearance, headingLevel, iconPlacement. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 141.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 29.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: headingLevel, label. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaAccordionItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaAccordionItem: [0.93, 0.50] radius: 8, color: #1a7f37
    WaDetails: [0.65, 0.51]
    A11yAccordion: [0.58, 0.21]
    A11yCollapsible: [0.46, 0.21]
    NavigationMenuTrigger: [0.44, 0.40]
    CollapsibleTrigger: [0.43, 0.32]
    A11yChip: [0.41, 0.09]
    A11yPopover: [0.40, 0.21]
    WaCarousel: [0.40, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaDetails](awesome-me-webawesome-wadetails.md) | @awesome.me/webawesome | Lit | 78.1 | Both have a region that can carry a label and show content, and have a button that can control another part and open and close. | This one is a region and WaDetails is a group. Only this one can appear only sometimes, and has a button in a heading and a heading. Only WaDetails has a region in a group and a button in a group. |
| [A11yAccordion](../rhodist-pilot-spark-web/spark-a11yaccordion.md) | spark | React | 59.7 | Both are regions. Both have a region that can carry a label and show content, and have a button that can control another part and open and close. | Only this one has a button that can respond to keys, take focus and be disabled. Only A11yAccordion has a heading that can show content, and has an icon in a heading. |
| [A11yCollapsible](../rhodist-pilot-spark-web/spark-a11ycollapsible.md) | spark | React | 59.7 | Both are regions. Both have a button that can control another part, open and close, be disabled and show content. | Only this one has a region that can carry a label, and has a button that can respond to keys and take focus. Only A11yCollapsible can be hidden, and has a button that can announce changes and show that it is busy. |
| [NavigationMenuTrigger](../rhodist-pilot-bits-ui/bits-ui-navigationmenutrigger.md) | bits-ui | Svelte | 71.3 | Both have a button that can control another part, open and close, respond to keys and take focus. | This one is a region and NavigationMenuTrigger is a button. Only this one has a region that can carry a label and show content, and has a button in a heading. Only NavigationMenuTrigger has a button that can react to hover, and has text that can control another part. |
| [CollapsibleTrigger](../rhodist-pilot-bits-ui/bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both have a button that can control another part, open and close, respond to keys and be disabled. | This one is a region and CollapsibleTrigger is a button. Only this one has a region that can carry a label and show content, and has a button that can take focus. Only CollapsibleTrigger has room for content. |
| [A11yChip](../rhodist-pilot-spark-web/spark-a11ychip.md) | spark | React | 52.9 | Both are regions. Both have a button that can take focus, be disabled and show content, and have text that can show content. | Only this one has a region that can carry a label, and has a button that can control another part and open and close. Only A11yChip has a button that can carry a label, has text that can be pressed, and has a button in text. |
| [A11yPopover](../rhodist-pilot-spark-web/spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both have a region that can show content, and have a button that can be disabled, show content and be pressed. | Only this one has a button that can control another part, open and close and respond to keys. Only A11yPopover can be hidden, and has a button that can announce changes and show that it is busy. |
| [WaCarousel](awesome-me-webawesome-wacarousel.md) | @awesome.me/webawesome | Lit | 71.1 | Both are regions. Both have a region that can carry a label, and have a button that can control another part, be disabled and show content. | Only this one has a button that can open and close, and has a button in a heading and a heading. Only WaCarousel has a tab list that can control another part, and has a tab that can carry a label and respond to keys. |
