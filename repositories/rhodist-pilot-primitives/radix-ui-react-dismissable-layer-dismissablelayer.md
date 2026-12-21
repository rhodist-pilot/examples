---
name: DismissableLayer
repository: rhodist-pilot/primitives
source: packages/react/dismissable-layer/src/dismissable-layer.tsx
framework: React
written or installed: written
owner: none
score: 77.7
findings:
  - accessibility tests
  - component description
  - composed content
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
rhodist version: source-42e1f44fabbe
---

# DismissableLayer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DismissableLayer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DismissableLayer"]{1.0000, 1.0000, 0.3571, 0.5692, 0.8572, 0.7553, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 27. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 416 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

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
    A: [0.06, 0.41]
    Accordion: [0.06, 0.58]
    Accordion.Item: [0.06, 0.53]
    AccordionDemoCustomItem: [0.06, 0.15]
    AccordionItem · base-ui/react: [0.06, 0.54]
    AccordionItem · radix-ui/react-accordion: [0.06, 0.50]
    AccordionRoot: [0.06, 0.55]
    Affix: [0.06, 0.30]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in A: what it is for. |
| [Accordion](../rhodist-pilot-spark-web/spark-ui-components-accordion.md) | @spark-ui/components | React | 82.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Accordion.Item](../rhodist-pilot-spark-web/spark-ui-components-accordion-item.md) | @spark-ui/components | React | 79.3 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionDemoCustomItem](../rhodist-pilot-bits-ui/docs-accordiondemocustomitem.md) | docs | Svelte | 56.6 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoCustomItem: what it is for. |
| [AccordionItem · @base-ui/react](../mui-base-ui/base-ui-react-accordionitem.md) | @base-ui/react | React | 80.4 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionItem · @radix-ui/react-accordion](radix-ui-react-accordion-accordionitem.md) | @radix-ui/react-accordion | React | 77.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) | @base-ui/react | React | 80.6 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in Affix: what it is for. |
