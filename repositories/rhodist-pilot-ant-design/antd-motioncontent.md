---
name: MotionContent
repository: rhodist-pilot/ant-design
source: components/tooltip/UniqueProvider/MotionContent.tsx
framework: React
written or installed: written
owner: none
score: 60.37
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - required input defaults
  - style overrides
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# MotionContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MotionContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MotionContent"]{1.0000, 0.4000, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 0.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: children. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: children. Add a type to each one. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 66.9 KB of code from outside its repository, mostly from @rc-component/motion, @rc-component/util, react-is. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CSSMotion"] --> c["MotionContent"]
```

## Similarity

```mermaid
quadrantChart
    title MotionContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MotionContent: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.36, 0.53]
    AccordionContent: [0.36, 0.62]
    AccordionItem: [0.36, 0.64]
    AlertDialogContent: [0.36, 0.55]
    AlertDialogOverlay: [0.36, 0.72]
    AnchorAdapter: [0.36, 0.70]
    AnimatedNavigationItem: [0.36, 0.75]
    AnimatedNavigationItemLayout: [0.36, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accordion](../rhodist-pilot-bits-ui/bits-ui-accordion.md) | bits-ui | Svelte | 62.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionContent](../rhodist-pilot-bits-ui/bits-ui-accordioncontent.md) | bits-ui | Svelte | 67.8 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AccordionItem](../rhodist-pilot-bits-ui/bits-ui-accordionitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogContent](../rhodist-pilot-bits-ui/bits-ui-alertdialogcontent.md) | bits-ui | Svelte | 63.6 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogOverlay](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnchorAdapter](../rhodist-pilot-naive-ui/naive-ui-anchoradapter.md) | naive-ui | Vue | 72.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItem](../compose-material3/material3-animatednavigationitem.md) | material3 | Jetpack Compose | 75.2 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedNavigationItemLayout](../compose-material3/material3-animatednavigationitemlayout.md) | material3 | Jetpack Compose | 65.4 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
