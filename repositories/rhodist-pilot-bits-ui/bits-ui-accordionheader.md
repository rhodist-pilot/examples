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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, children, child, ref. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
