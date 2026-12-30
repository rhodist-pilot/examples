---
name: Accordion.ItemTrigger
repository: rhodist-pilot/spark-web
source: packages/components/src/accordion/AccordionItemTrigger.tsx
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
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Accordion.ItemTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Accordion.ItemTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Accordion.ItemTrigger"]{1.0000, 0.8889, 0.5625, 0.7400, 0.1667, 0.9167, 0.8819, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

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

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ArrowHorizontalDown"] --> c["Accordion.ItemTrigger"]
  p1["BaseAccordion.Trigger"] --> c
  p2["Icon"] --> c
  c --> u0["A11yAccordion"]
```

**Components built on Accordion.ItemTrigger**

- [A11yAccordion](spark-a11yaccordion.md)

## Similarity

```mermaid
quadrantChart
    title Accordion.ItemTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Accordion.ItemTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionTrigger · base-ui/react: [0.73, 0.57]
    Collapsible.Trigger: [0.73, 0.51]
    CollapsibleTrigger · base-ui/react: [0.73, 0.63]
    AccordionTrigger · radix-ui/react-accordion: [0.65, 0.43]
    CollapsibleTrigger · radix-ui/react-collapsible: [0.65, 0.47]
    PopoverTrigger: [0.62, 0.45]
    AlertDialogTrigger: [0.61, 0.40]
    DialogTrigger: [0.61, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionTrigger · @base-ui/react](../mui-base-ui/base-ui-react-accordiontrigger.md) | @base-ui/react | React | 83.5 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has text that can show content. |
| [Collapsible.Trigger](spark-ui-components-collapsible-trigger.md) | @spark-ui/components | React | 80.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has text that can show content. |
| [CollapsibleTrigger · @base-ui/react](../mui-base-ui/base-ui-react-collapsibletrigger.md) | @base-ui/react | React | 87.2 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has text that can show content. |
| [AccordionTrigger · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has text that can show content. Only AccordionTrigger · @radix-ui/react-accordion has a button that can be disabled. |
| [CollapsibleTrigger · @radix-ui/react-collapsible](../rhodist-pilot-primitives/radix-ui-react-collapsible-collapsibletrigger.md) | @radix-ui/react-collapsible | React | 77.6 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has text that can show content. Only CollapsibleTrigger · @radix-ui/react-collapsible has a button that can be disabled. |
| [PopoverTrigger](../rhodist-pilot-primitives/radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 76.2 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has text that can show content, and has an icon that can show content. Only PopoverTrigger has a button that can open a popup. |
| [AlertDialogTrigger](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has text that can show content. Only AlertDialogTrigger has a button that can open a popup. |
| [DialogTrigger](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 75.9 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has text that can show content. Only DialogTrigger has a button that can open a popup. |
