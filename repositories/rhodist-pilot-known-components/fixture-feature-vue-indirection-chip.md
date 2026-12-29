---
name: Chip
repository: rhodist-pilot/known-components
source: feature-vue-indirection/src/Chip/Chip.ts
framework: Vue
written or installed: written
owner: none
score: 88.16
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - interaction tests
  - typed inputs
  - visual regression baseline
very similar components:
  - Tag
component version: 1.2.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Chip

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Chip
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Chip"]{1.0000, 1.0000, 0.9167, 0.8125, 0.3077, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: tone. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Chip
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Chip · fixture/feature-vue-indirection: [0.93, 0.50] radius: 8, color: #1a7f37
    Tag: [0.86, 0.30]
    Chip · fixture/feature-npm-peers: [0.65, 0.37]
    DemoCodeContainer: [0.61, 0.06]
    DemoCodeTabs: [0.61, 0.14]
    Banner: [0.59, 0.30]
    ContextMenuForceMountTest: [0.49, 0.29]
    ContextMenuTest: [0.49, 0.28]
    DropdownMenuForceMountTest: [0.49, 0.29]
```

The most similar is Tag. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tag](fixture-feature-unshipped-demo-tag.md) | @fixture/feature-unshipped-demo | React | 76.5 | Both are text. Both have a button that can carry a label and be pressed, have text that can show content, and have a button in text. | — |
| [Chip · @fixture/feature-npm-peers](fixture-feature-npm-peers-chip.md) | @fixture/feature-npm-peers | React | 80.5 | Both are text. Both have a button that can carry a label and be pressed, have text that can show content, and have a button in text. | Only Chip · @fixture/feature-npm-peers has a button that can respond to keys. |
| [DemoCodeContainer](../rhodist-pilot-bits-ui/docs-democodecontainer.md) | docs | Svelte | 62.0 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a button in text and room for content in text. Only DemoCodeContainer has a button and room for content. Not found in DemoCodeContainer: what it is for. |
| [DemoCodeTabs](../rhodist-pilot-bits-ui/docs-democodetabs.md) | docs | Svelte | 66.5 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a button in text and room for content in text. Only DemoCodeTabs has a button and room for content. Not found in DemoCodeTabs: what it is for. |
| [Banner](../vendor-ui-kit/vendor-ui-kit-banner.md) | @vendor/ui-kit | React | 76.1 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is text and Banner is a status. Only this one has a button in text. Only Banner has a button in a status and text in a status. |
| [ContextMenuForceMountTest](../rhodist-pilot-bits-ui/tests-contextmenuforcemounttest.md) | tests | Svelte | 75.6 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is text and ContextMenuForceMountTest is a main. Only this one has a button in text and room for content in text. Only ContextMenuForceMountTest has a button that can show content, and has text in a main and a button in a main. |
| [ContextMenuTest](../rhodist-pilot-bits-ui/tests-contextmenutest.md) | tests | Svelte | 75.0 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is text and ContextMenuTest is a main. Only this one has a button in text and room for content in text. Only ContextMenuTest has a button that can show content, and has text in a main and a button in a main. |
| [DropdownMenuForceMountTest](../rhodist-pilot-bits-ui/tests-dropdownmenuforcemounttest.md) | tests | Svelte | 75.6 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is text and DropdownMenuForceMountTest is a main. Only this one has a button in text and room for content in text. Only DropdownMenuForceMountTest has a button that can show content, and has text in a main and a button in a main. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
