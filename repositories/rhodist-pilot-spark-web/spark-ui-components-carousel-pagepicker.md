---
name: Carousel.PagePicker
repository: rhodist-pilot/spark-web
source: packages/components/src/carousel/CarouselPagePicker.tsx
framework: React
written or installed: written
owner: none
score: 70.92
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - translatable text
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Carousel.PagePicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Carousel.PagePicker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Carousel.PagePicker"]{1.0000, 0.6667, 0.5625, 0.7000, 0.1667, 1.0000, 0.8819, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 19.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Carousel.PagePicker"] --> u0["OneSlidePerMove"]
  c --> u1["TwoSlidesPerPage"]
```

**Components built on Carousel.PagePicker**

- [OneSlidePerMove](spark-oneslidepermove.md)
- [TwoSlidesPerPage](spark-twoslidesperpage.md)

## Similarity

```mermaid
quadrantChart
    title Carousel.PagePicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Carousel.PagePicker: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.06, 0.53]
    Accordion: [0.06, 0.69]
    Accordion.Item: [0.06, 0.64]
    AccordionDemoCustomItem: [0.06, 0.26]
    AccordionItem · base-ui/react: [0.06, 0.69]
    AccordionItem · radix-ui/react-accordion: [0.06, 0.61]
    AccordionRoot: [0.06, 0.66]
    Affix: [0.06, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in A: what it is for. |
| [Accordion](spark-ui-components-accordion.md) | @spark-ui/components | React | 82.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Accordion.Item](spark-ui-components-accordion-item.md) | @spark-ui/components | React | 79.3 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionDemoCustomItem](../rhodist-pilot-bits-ui/docs-accordiondemocustomitem.md) | docs | Svelte | 56.6 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoCustomItem: what it is for. |
| [AccordionItem · @base-ui/react](../mui-base-ui/base-ui-react-accordionitem.md) | @base-ui/react | React | 82.3 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionItem · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionitem.md) | @radix-ui/react-accordion | React | 77.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) | @base-ui/react | React | 80.6 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in Affix: what it is for. |
