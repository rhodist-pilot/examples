---
name: Tag
repository: rhodist-pilot/known-components
source: feature-unshipped-demo/src/Tag/Tag.tsx
framework: React
written or installed: written
owner: none
score: 76.46
findings:
  - edge case coverage
  - element access
  - null tolerance
  - style overrides
  - test existence
  - translatable text
  - usage examples
very similar components:
  - Chip
component version: 1.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Tag

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tag
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Tag"]{1.0000, 1.0000, 0.8000, 0.9375, 0.0000, 1.0000, 1.0000, 1.0000, 0.6667, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. 2 found. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Tag
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tag: [0.93, 0.50] radius: 8, color: #1a7f37
    Chip · fixture/feature-vue-indirection: [0.86, 0.70]
    Chip · fixture/feature-npm-peers: [0.65, 0.57]
    DemoCodeContainer: [0.61, 0.26]
    DemoCodeTabs: [0.61, 0.33]
    Banner: [0.59, 0.49]
    ContextMenuForceMountTest: [0.49, 0.49]
    ContextMenuTest: [0.49, 0.48]
    DropdownMenuForceMountTest: [0.49, 0.49]
```

The most similar is Chip · @fixture/feature-vue-indirection. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Chip · @fixture/feature-vue-indirection](fixture-feature-vue-indirection-chip.md) | @fixture/feature-vue-indirection | Vue | 88.2 | Both are text. Both have a button that can carry a label and be pressed, have text that can show content, and have a button in text. | — |
| [Chip · @fixture/feature-npm-peers](fixture-feature-npm-peers-chip.md) | @fixture/feature-npm-peers | React | 80.5 | Both are text. Both have a button that can carry a label and be pressed, have text that can show content, and have a button in text. | Only Chip · @fixture/feature-npm-peers has a button that can respond to keys. |
| [DemoCodeContainer](../rhodist-pilot-bits-ui/docs-democodecontainer.md) | docs | Svelte | 62.0 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a button in text and room for content in text. Only DemoCodeContainer has a button and room for content. Not found in DemoCodeContainer: what it is for. |
| [DemoCodeTabs](../rhodist-pilot-bits-ui/docs-democodetabs.md) | docs | Svelte | 66.5 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a button in text and room for content in text. Only DemoCodeTabs has a button and room for content. Not found in DemoCodeTabs: what it is for. |
| [Banner](../vendor-ui-kit/vendor-ui-kit-banner.md) | @vendor/ui-kit | React | 76.1 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is text and Banner is a status. Only this one has a button in text. Only Banner has a button in a status and text in a status. |
| [ContextMenuForceMountTest](../rhodist-pilot-bits-ui/tests-contextmenuforcemounttest.md) | tests | Svelte | 75.6 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is text and ContextMenuForceMountTest is a main. Only this one has a button in text and room for content in text. Only ContextMenuForceMountTest has a button that can show content, and has text in a main and a button in a main. |
| [ContextMenuTest](../rhodist-pilot-bits-ui/tests-contextmenutest.md) | tests | Svelte | 75.0 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is text and ContextMenuTest is a main. Only this one has a button in text and room for content in text. Only ContextMenuTest has a button that can show content, and has text in a main and a button in a main. |
| [DropdownMenuForceMountTest](../rhodist-pilot-bits-ui/tests-dropdownmenuforcemounttest.md) | tests | Svelte | 75.6 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is text and DropdownMenuForceMountTest is a main. Only this one has a button in text and room for content in text. Only DropdownMenuForceMountTest has a button that can show content, and has text in a main and a button in a main. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
