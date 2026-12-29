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
rhodist version: source-104857db1256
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 8.5 KB of code from outside its repository, mostly from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-compose-refs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: asChild, ref, children, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
