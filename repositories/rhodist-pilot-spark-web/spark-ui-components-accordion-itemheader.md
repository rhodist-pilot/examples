---
name: Accordion.ItemHeader
repository: rhodist-pilot/spark-web
source: packages/components/src/accordion/AccordionItemHeader.tsx
framework: React
written or installed: written
owner: none
score: 80.06
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - AlertTitle
  - H1
  - H2
  - H3
  - H4
  - H5
  - H6
  - NzListItemMetaTitle
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Accordion.ItemHeader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Accordion.ItemHeader
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Accordion.ItemHeader"]{1.0000, 0.8889, 0.5625, 0.7400, 0.1667, 1.0000, 0.8819, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 8.5 KB of code from outside its repository, most of it from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-compose-refs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: asChild, ref, children, className. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Accordion.ItemHeader"] --> u0["A11yAccordion"]
```

**Components built on Accordion.ItemHeader**

- [A11yAccordion](spark-a11yaccordion.md)

## Similarity

```mermaid
quadrantChart
    title Accordion.ItemHeader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Accordion.ItemHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertTitle: [0.76, 0.17]
    H1: [0.76, 0.09]
    H2: [0.76, 0.09]
    H3: [0.76, 0.09]
    H4: [0.76, 0.09]
    H5: [0.76, 0.09]
    H6: [0.76, 0.09]
    NzListItemMetaTitle: [0.76, 0.42]
```

The most similar is AlertTitle. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertTitle](../rhodist-pilot-bits-ui/docs-alerttitle.md) | docs | Svelte | 60.4 | Both are headings. Both have a heading that can show content, and have room for content in a heading. | — |
| [H1](../rhodist-pilot-bits-ui/docs-h1.md) | docs | Svelte | 55.4 | Both are headings. Both have a heading that can show content, and have room for content in a heading. | — |
| [H2](../rhodist-pilot-bits-ui/docs-h2.md) | docs | Svelte | 55.4 | Both are headings. Both have a heading that can show content, and have room for content in a heading. | — |
| [H3](../rhodist-pilot-bits-ui/docs-h3.md) | docs | Svelte | 55.4 | Both are headings. Both have a heading that can show content, and have room for content in a heading. | — |
| [H4](../rhodist-pilot-bits-ui/docs-h4.md) | docs | Svelte | 55.4 | Both are headings. Both have a heading that can show content, and have room for content in a heading. | — |
| [H5](../rhodist-pilot-bits-ui/docs-h5.md) | docs | Svelte | 55.4 | Both are headings. Both have a heading that can show content, and have room for content in a heading. | — |
| [H6](../rhodist-pilot-bits-ui/docs-h6.md) | docs | Svelte | 55.4 | Both are headings. Both have a heading that can show content, and have room for content in a heading. | — |
| [NzListItemMetaTitle](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmetatitle.md) | ng-zorro-antd | Angular | 75.1 | Both are headings. Both have a heading that can show content, and have room for content in a heading. | — |
