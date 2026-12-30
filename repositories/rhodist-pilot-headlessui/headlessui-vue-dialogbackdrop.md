---
name: DialogBackdrop
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/dialog/dialog.ts
framework: Vue
written or installed: written
owner: none
score: 82.47
findings:
  - component description
  - edge case coverage
  - input documentation
  - simple functions
  - small files
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DialogBackdrop

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DialogBackdrop
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DialogBackdrop"]{1.0000, 1.0000, 1.0000, 0.0714, 0.7400, 1.0000, 0.7192, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, id. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 47 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 411 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 65.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 9.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ForcePortalRoot"] --> c["DialogBackdrop"]
  p1["Portal"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DialogBackdrop
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DialogBackdrop: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectSeparator: [0.59, 0.31]
    BorderBeam: [0.51, 0.37]
    BorderBeamEffect: [0.51, 0.37]
    NavigationMenuIndicator: [0.51, 0.36]
    AlertDialogContent: [0.34, 0.30]
    AlertDialogFlowRow: [0.34, 0.17]
    AlertDialogImpl: [0.34, 0.17]
    Composite: [0.34, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectSeparator](../rhodist-pilot-primitives/radix-ui-react-select-selectseparator.md) | @radix-ui/react-select | React | 71.1 | Both can appear elsewhere on the page, be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [BorderBeam](../rhodist-pilot-ant-design/antd-borderbeam.md) | antd | React | 74.8 | Both can appear elsewhere on the page, be hidden and show content. | Only BorderBeam can appear only sometimes. Not found in either: what it is for and what it is made of. |
| [BorderBeamEffect](../rhodist-pilot-ant-design/antd-borderbeameffect.md) | antd | React | 74.5 | Both can appear elsewhere on the page, be hidden and show content. | Only BorderBeamEffect can appear only sometimes. Not found in either: what it is for and what it is made of. |
| [NavigationMenuIndicator](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenuindicator.md) | @radix-ui/react-navigation-menu | React | 74.2 | Both can appear elsewhere on the page, be hidden and show content. | Only NavigationMenuIndicator can appear only sometimes. Not found in either: what it is for and what it is made of. |
| [AlertDialogContent](../compose-material3/material3-alertdialogcontent.md) | material3 | Jetpack Compose | 70.3 | Both can appear elsewhere on the page and show content. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. Not found in AlertDialogContent: what it is for. |
| [AlertDialogFlowRow](../compose-material3/material3-alertdialogflowrow.md) | material3 | Jetpack Compose | 62.5 | Both can appear elsewhere on the page and show content. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. Not found in AlertDialogFlowRow: what it is for. |
| [AlertDialogImpl](../compose-material3/material3-alertdialogimpl.md) | material3 | Jetpack Compose | 62.5 | Both can appear elsewhere on the page and show content. | Only this one can be hidden. Not found in this one: what it is for and what it is made of. |
| [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) | @floating-ui/react | React | 84.0 | Both can appear elsewhere on the page and show content. | Only this one can be hidden. Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
