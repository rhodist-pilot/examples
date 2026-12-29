---
name: DismissableLayer
repository: rhodist-pilot/primitives
source: packages/react/dismissable-layer/src/dismissable-layer.tsx
framework: React
written or installed: written
owner: none
score: 79.3
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few runtime dependencies
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DismissableLayer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DismissableLayer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DismissableLayer"]{1.0000, 1.0000, 0.3571, 0.5692, 0.8572, 0.7553, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 27 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 416 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Primitive.div"] --> c["DismissableLayer"]
  c --> u0["DialogContent"]
  c --> u1["HoverCardContent"]
  c --> u2["MenuContent"]
  c --> u3["MenuSubContent"]
  c --> u4["NavigationMenuContent"]
  c --> u5["NavigationMenuViewport"]
  c --> u6["PopoverContent"]
  c --> u7["SelectContent"]
  c --> u8["Toast"]
  c --> u9["TooltipContent"]
```

**Components built on DismissableLayer**

- [DialogContent](radix-ui-react-dialog-dialogcontent.md)
- [HoverCardContent](radix-ui-react-hover-card-hovercardcontent.md)
- [MenuContent](radix-ui-react-menu-menucontent.md)
- [MenuSubContent](radix-ui-react-menu-menusubcontent.md)
- [NavigationMenuContent](radix-ui-react-navigation-menu-navigationmenucontent.md)
- [NavigationMenuViewport](radix-ui-react-navigation-menu-navigationmenuviewport.md)
- [PopoverContent](radix-ui-react-popover-popovercontent.md)
- [SelectContent](radix-ui-react-select-selectcontent.md)
- [Toast](radix-ui-react-toast-toast.md)
- [TooltipContent](radix-ui-react-tooltip-tooltipcontent.md)

## Similarity

```mermaid
quadrantChart
    title DismissableLayer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DismissableLayer: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.06, 0.39]
    Accordion: [0.06, 0.55]
    Accordion.Item: [0.06, 0.50]
    AccordionDemoCustomItem: [0.06, 0.12]
    AccordionItem · base-ui/react: [0.06, 0.55]
    AccordionItem · radix-ui/react-accordion: [0.06, 0.47]
    AccordionRoot: [0.06, 0.52]
    Affix: [0.06, 0.27]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in A: what it is for. |
| [Accordion](../rhodist-pilot-spark-web/spark-ui-components-accordion.md) | @spark-ui/components | React | 82.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Accordion.Item](../rhodist-pilot-spark-web/spark-ui-components-accordion-item.md) | @spark-ui/components | React | 79.3 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionDemoCustomItem](../rhodist-pilot-bits-ui/docs-accordiondemocustomitem.md) | docs | Svelte | 56.6 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoCustomItem: what it is for. |
| [AccordionItem · @base-ui/react](../mui-base-ui/base-ui-react-accordionitem.md) | @base-ui/react | React | 82.3 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionItem · @radix-ui/react-accordion](radix-ui-react-accordion-accordionitem.md) | @radix-ui/react-accordion | React | 77.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) | @base-ui/react | React | 80.6 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in Affix: what it is for. |
