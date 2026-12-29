---
name: Accordion
repository: rhodist-pilot/primitives
source: packages/react/accordion/src/accordion.tsx
framework: React
written or installed: written
owner: none
score: 71.96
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

# Accordion

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Accordion
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Accordion"]{1.0000, 0.8000, 0.0714, 0.8200, 0.5715, 0.8633, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeAccordion, type. Say what each one controls, which values it accepts and its default. _Effort: small._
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
  p0["AccordionImpl"] --> c["Accordion"]
  p1["AccordionImplMultiple"] --> c
  p2["AccordionImplSingle"] --> c
  p3["Primitive.div"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Accordion
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Accordion: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuList: [0.30, 0.64]
    TableBodyCellRenderer: [0.30, 0.35]
    CdkTree: [0.23, 0.77]
    ScrollingList.Items: [0.23, 0.62]
    Calendar: [0.23, 0.45]
    RangeCalendar: [0.23, 0.46]
    PopoverClose: [0.20, 0.39]
    SliderThumb: [0.17, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenuList](../mui-base-ui/base-ui-react-navigationmenulist.md) | @base-ui/react | React | 80.5 | Both can respond to keys, appear only sometimes and show content. | Not found in either: what it is for. |
| [TableBodyCellRenderer](../rhodist-pilot-spark-web/spark-ui-components-tablebodycellrenderer.md) | @spark-ui/components | React | 63.1 | Both can respond to keys, appear only sometimes and show content. | Only TableBodyCellRenderer has text in a cell and room for content in text. Not found in this one: what it is for. |
| [CdkTree](../angular-components/angular-cdk-cdktree.md) | @angular/cdk | Angular | 88.0 | Both can respond to keys and show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [ScrollingList.Items](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-items.md) | @spark-ui/components | React | 79.3 | Both can respond to keys and show content. | Only this one can appear only sometimes. Only ScrollingList.Items has room for content in a list. Not found in this one: what it is for. |
| [Calendar](../rhodist-pilot-bits-ui/bits-ui-calendar.md) | bits-ui | Svelte | 69.0 | Both can respond to keys, appear only sometimes and show content. | Not found in either: what it is for. |
| [RangeCalendar](../rhodist-pilot-bits-ui/bits-ui-rangecalendar.md) | bits-ui | Svelte | 69.5 | Both can respond to keys, appear only sometimes and show content. | Not found in either: what it is for. |
| [PopoverClose](../rhodist-pilot-bits-ui/bits-ui-popoverclose.md) | bits-ui | Svelte | 65.6 | Both can respond to keys, appear only sometimes and show content. | Only PopoverClose has a button that can be pressed, and has room for content in a button. Not found in this one: what it is for. |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can respond to keys, appear only sometimes and show content. | Only SliderThumb has text that can take focus, and has room for content in text. Not found in either: what it is for. |
