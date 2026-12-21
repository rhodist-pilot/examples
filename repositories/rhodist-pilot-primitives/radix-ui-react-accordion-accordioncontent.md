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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeAccordion. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 9 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 18. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 432 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
    Drawer.Footer: [0.60, 0.51]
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
| [Drawer.Footer](../rhodist-pilot-spark-web/spark-ui-components-drawer-footer.md) | @spark-ui/components | React | 75.4 | Both are regions. Both have a region that can show content. | Only this one can be hidden. Not found in this one: what it is made of. |
| [Drawer.Header](../rhodist-pilot-spark-web/spark-ui-components-drawer-header.md) | @spark-ui/components | React | 77.4 | Both are regions. Both have a region that can show content. | Only this one can be hidden. Not found in this one: what it is made of. |
| [PageHeader](../rhodist-pilot-bits-ui/docs-pageheader.md) | docs | Svelte | 55.4 | Both are regions. Both have a region that can show content. | Only this one can be hidden. Not found in this one: what it is made of. |
