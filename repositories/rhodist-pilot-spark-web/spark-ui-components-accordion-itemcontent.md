---
name: Accordion.ItemContent
repository: rhodist-pilot/spark-web
source: packages/components/src/accordion/AccordionItemContent.tsx
framework: React
written or installed: written
owner: none
score: 79.29
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - AccordionPanel
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Accordion.ItemContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Accordion.ItemContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Accordion.ItemContent"]{1.0000, 0.8889, 0.5625, 0.7400, 0.1667, 0.9167, 0.8819, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: asChild, ref, className, children. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseAccordion.Panel"] --> c["Accordion.ItemContent"]
  c --> u0["A11yAccordion"]
```

**Components built on Accordion.ItemContent**

- [A11yAccordion](spark-a11yaccordion.md)

## Similarity

```mermaid
quadrantChart
    title Accordion.ItemContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Accordion.ItemContent: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionPanel: [0.84, 0.48]
    Drawer.Footer: [0.48, 0.44]
    Card.Type: [0.48, 0.57]
    CalendarHeader: [0.47, 0.18]
    AlertDialog.Footer: [0.44, 0.47]
    AlertDialog.Header: [0.44, 0.47]
    Carousel: [0.44, 0.54]
    Dialog.Footer: [0.44, 0.47]
```

The most similar is AccordionPanel. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionPanel](../mui-base-ui/base-ui-react-accordionpanel.md) | @base-ui/react | React | 78.0 | Both are regions. Both can appear only sometimes, and have a region that can carry a label and show content. | — |
| [Drawer.Footer](spark-ui-components-drawer-footer.md) | @spark-ui/components | React | 75.4 | Both are regions. Both have a region that can show content. | Only this one can appear only sometimes, and has a region that can carry a label. |
| [Card.Type](spark-ui-components-card-type.md) | @spark-ui/components | React | 83.3 | Both are regions. Both can appear only sometimes, and have a region that can show content. | Only this one has a region that can carry a label. Only Card.Type has room for content in a region. |
| [CalendarHeader](../rhodist-pilot-bits-ui/bits-ui-calendarheader.md) | bits-ui | Svelte | 60.2 | Both are regions. Both can appear only sometimes, and have a region that can show content. | Only this one has a region that can carry a label. Only CalendarHeader has room for content in a region and room for content. |
| [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only this one can appear only sometimes, and has a region that can carry a label. Only AlertDialog.Footer has room for content in a region. |
| [AlertDialog.Header](spark-ui-components-alertdialog-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only this one can appear only sometimes, and has a region that can carry a label. Only AlertDialog.Header has room for content in a region. |
| [Carousel](spark-ui-components-carousel.md) | @spark-ui/components | React | 81.5 | Both are regions. Both have a region that can show content. | Only this one can appear only sometimes, and has a region that can carry a label. Only Carousel has room for content in a region. |
| [Dialog.Footer](spark-ui-components-dialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only this one can appear only sometimes, and has a region that can carry a label. Only Dialog.Footer has room for content in a region. |
