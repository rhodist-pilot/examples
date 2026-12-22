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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 47. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 411 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 65003 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 9659 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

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
