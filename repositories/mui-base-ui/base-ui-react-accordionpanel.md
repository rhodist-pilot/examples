---
name: AccordionPanel
repository: mui/base-ui
source: accordion/panel/AccordionPanel.mjs
framework: React
written or installed: installed
author: MUI Team
score: 78.03
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - simple functions
very similar components:
  - Accordion.ItemContent
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# AccordionPanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AccordionPanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["AccordionPanel"]{0.7500, 1.0000, 0.8333, 0.4762, 0.8572, 0.8417, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `AccordionPanel.mjs:22`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `AccordionPanel.mjs:26`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 36.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["AccordionPanel"] --> u0["Accordion.ItemContent"]
```

**Components built on AccordionPanel**

- [Accordion.ItemContent](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemcontent.md)

## Similarity

```mermaid
quadrantChart
    title AccordionPanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AccordionPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion.ItemContent: [0.84, 0.52]
    Drawer.Footer: [0.48, 0.47]
    Card.Type: [0.48, 0.59]
    CalendarHeader: [0.47, 0.20]
    AlertDialog.Footer: [0.44, 0.49]
    AlertDialog.Header: [0.44, 0.49]
    Carousel: [0.44, 0.56]
    Dialog.Footer: [0.44, 0.49]
```

The most similar is Accordion.ItemContent. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accordion.ItemContent](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemcontent.md) | @spark-ui/components | React | 79.3 | Both are regions. Both can appear only sometimes, and have a region that can carry a label and show content. | — |
| [Drawer.Footer](../rhodist-pilot-spark-web/spark-ui-components-drawer-footer.md) | @spark-ui/components | React | 76.3 | Both are regions. Both have a region that can show content. | Only this one can appear only sometimes, and has a region that can carry a label. |
| [Card.Type](../rhodist-pilot-spark-web/spark-ui-components-card-type.md) | @spark-ui/components | React | 83.3 | Both are regions. Both can appear only sometimes, and have a region that can show content. | Only this one has a region that can carry a label. Only Card.Type has room for content in a region. |
| [CalendarHeader](../rhodist-pilot-bits-ui/bits-ui-calendarheader.md) | bits-ui | Svelte | 60.2 | Both are regions. Both can appear only sometimes, and have a region that can show content. | Only this one has a region that can carry a label. Only CalendarHeader has room for content in a region and room for content. |
| [AlertDialog.Footer](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only this one can appear only sometimes, and has a region that can carry a label. Only AlertDialog.Footer has room for content in a region. |
| [AlertDialog.Header](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only this one can appear only sometimes, and has a region that can carry a label. Only AlertDialog.Header has room for content in a region. |
| [Carousel](../rhodist-pilot-spark-web/spark-ui-components-carousel.md) | @spark-ui/components | React | 81.5 | Both are regions. Both have a region that can show content. | Only this one can appear only sometimes, and has a region that can carry a label. Only Carousel has room for content in a region. |
| [Dialog.Footer](../rhodist-pilot-spark-web/spark-ui-components-dialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only this one can appear only sometimes, and has a region that can carry a label. Only Dialog.Footer has room for content in a region. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
