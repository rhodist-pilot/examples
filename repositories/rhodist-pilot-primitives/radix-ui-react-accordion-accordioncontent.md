---
name: AccordionContent
repository: rhodist-pilot/primitives
source: packages/react/accordion/src/accordion.tsx
framework: React
written or installed: written
owner: none
score: 75.08
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.3.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# AccordionContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AccordionContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["AccordionContent"]{1.0000, 1.0000, 0.8000, 0.0714, 0.8200, 0.5715, 0.8633, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeAccordion. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 9 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 432 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CollapsiblePrimitive.Content"] --> c["AccordionContent"]
```

## Similarity

```mermaid
quadrantChart
    title AccordionContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AccordionContent: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Footer: [0.60, 0.54]
    AlertDialog.Header: [0.60, 0.54]
    Carousel: [0.60, 0.61]
    Dialog.Footer: [0.60, 0.54]
    Dialog.Header: [0.60, 0.54]
    Drawer.Footer: [0.60, 0.52]
    Drawer.Header: [0.60, 0.54]
    PageHeader: [0.60, 0.17]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Footer](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only this one can be hidden. Not found in this one: what it is made of. |
| [AlertDialog.Header](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only this one can be hidden. Not found in this one: what it is made of. |
| [Carousel](../rhodist-pilot-spark-web/spark-ui-components-carousel.md) | @spark-ui/components | React | 81.5 | Both are regions. Both have a region that can show content. | Only this one can be hidden. Not found in this one: what it is made of. |
| [Dialog.Footer](../rhodist-pilot-spark-web/spark-ui-components-dialog-footer.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only this one can be hidden. Not found in this one: what it is made of. |
| [Dialog.Header](../rhodist-pilot-spark-web/spark-ui-components-dialog-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only this one can be hidden. Not found in this one: what it is made of. |
| [Drawer.Footer](../rhodist-pilot-spark-web/spark-ui-components-drawer-footer.md) | @spark-ui/components | React | 76.3 | Both are regions. Both have a region that can show content. | Only this one can be hidden. Not found in this one: what it is made of. |
| [Drawer.Header](../rhodist-pilot-spark-web/spark-ui-components-drawer-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only this one can be hidden. Not found in this one: what it is made of. |
| [PageHeader](../rhodist-pilot-bits-ui/docs-pageheader.md) | docs | Svelte | 55.4 | Both are regions. Both have a region that can show content. | Only this one can be hidden. Not found in this one: what it is made of. |
