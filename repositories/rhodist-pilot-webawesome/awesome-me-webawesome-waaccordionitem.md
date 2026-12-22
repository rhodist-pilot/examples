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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: appearance, headingLevel, iconPlacement. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 141432 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 29042 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: headingLevel, label. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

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
