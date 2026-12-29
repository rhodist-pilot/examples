---
name: AccordionHeader
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/accordion/components/accordion-header.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 67.08
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - DialogTitle
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# AccordionHeader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AccordionHeader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["AccordionHeader"]{0.7500, 1.0000, 0.7333, 0.1286, 0.0000, 0.7857, 0.9167, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: id, children, child, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title AccordionHeader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AccordionHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogTitle: [0.87, 0.50]
    Home: [0.42, 0.33]
    Accordion.ItemHeader: [0.42, 0.72]
    AlertTitle: [0.42, 0.39]
    H1: [0.42, 0.31]
    H2: [0.42, 0.31]
    H3: [0.42, 0.31]
    H4: [0.42, 0.31]
```

The most similar is DialogTitle. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DialogTitle](bits-ui-dialogtitle.md) | bits-ui | Svelte | 67.1 | Both are headings. Both have a heading that can carry a level and show content, and have room for content in a heading. | — |
| [Home](../rhodist-pilot-headlessui/playground-vue-home.md) | playground-vue | Vue | 57.0 | Both are headings. Both can appear only sometimes, have a heading that can show content, and have room for content. | Only this one has a heading that can carry a level, and has room for content in a heading. |
| [Accordion.ItemHeader](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemheader.md) | @spark-ui/components | React | 80.1 | Both are headings. Both have a heading that can show content, and have room for content in a heading. | Only this one can appear only sometimes, has a heading that can carry a level, and has room for content. |
| [AlertTitle](docs-alerttitle.md) | docs | Svelte | 60.4 | Both are headings. Both have a heading that can show content, and have room for content in a heading. | Only this one can appear only sometimes, has a heading that can carry a level, and has room for content. |
| [H1](docs-h1.md) | docs | Svelte | 55.4 | Both are headings. Both have a heading that can show content, and have room for content in a heading. | Only this one can appear only sometimes, has a heading that can carry a level, and has room for content. |
| [H2](docs-h2.md) | docs | Svelte | 55.4 | Both are headings. Both have a heading that can show content, and have room for content in a heading. | Only this one can appear only sometimes, has a heading that can carry a level, and has room for content. |
| [H3](docs-h3.md) | docs | Svelte | 55.4 | Both are headings. Both have a heading that can show content, and have room for content in a heading. | Only this one can appear only sometimes, has a heading that can carry a level, and has room for content. |
| [H4](docs-h4.md) | docs | Svelte | 55.4 | Both are headings. Both have a heading that can show content, and have room for content in a heading. | Only this one can appear only sometimes, has a heading that can carry a level, and has room for content. |
