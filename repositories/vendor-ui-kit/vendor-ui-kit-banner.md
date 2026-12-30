---
name: Banner
repository: vendor/ui-kit
source: src/Banner.tsx
framework: React
written or installed: installed
author: ui@vendor.example
score: 76.14
findings:
  - component description
  - element access
  - few hardcoded values
  - labels from page
  - semantic elements
  - spacing tokens
  - style overrides
  - theme compatibility
  - translatable text
very similar components: none
component version: 1.4.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Banner

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Banner
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Banner"]{0.8393, 0.2743, 0.8333, 0.5714, 1.0000, 1.0000, 1.0000, 0.6667, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Banner
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Banner · vendor/ui-kit: [0.93, 0.50] radius: 8, color: #1a7f37
    Banner · fixture/feature-rhodist-ignore: [0.69, 0.62]
    Chip: [0.59, 0.70]
    Tag: [0.59, 0.51]
    DemoCodeContainer: [0.58, 0.27]
    DemoCodeTabs: [0.58, 0.34]
    Toast: [0.54, 0.67]
    ContextMenuForceMountTest: [0.48, 0.49]
    ContextMenuTest: [0.48, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Banner · @fixture/feature-rhodist-ignore](../rhodist-pilot-known-components/fixture-feature-rhodist-ignore-banner.md) | @fixture/feature-rhodist-ignore | Vue | 83.5 | Both are statuses. Both have a button that can carry a label and be pressed, have text that can show content, and have a button in a status. | Only this one has room for content in text. Only Banner · @fixture/feature-rhodist-ignore has a status that can carry a label. |
| [Chip](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chip.md) | @fixture/feature-vue-indirection | Vue | 88.2 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is a status and Chip is text. Only this one has a button in a status and text in a status. Only Chip has a button in text. |
| [Tag](../rhodist-pilot-known-components/fixture-feature-unshipped-demo-tag.md) | @fixture/feature-unshipped-demo | React | 76.5 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is a status and Tag is text. Only this one has a button in a status and text in a status. Only Tag has a button in text. |
| [DemoCodeContainer](../rhodist-pilot-bits-ui/docs-democodecontainer.md) | docs | Svelte | 62.0 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a button in a status, a status and text in a status. Only DemoCodeContainer has a button, text and room for content. Not found in DemoCodeContainer: what it is for. |
| [DemoCodeTabs](../rhodist-pilot-bits-ui/docs-democodetabs.md) | docs | Svelte | 66.5 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a button in a status, a status and text in a status. Only DemoCodeTabs has a button, text and room for content. Not found in DemoCodeTabs: what it is for. |
| [Toast](../rhodist-pilot-known-components/fixture-feature-vue-imported-props-toast.md) | @fixture/feature-vue-imported-props | Vue | 86.1 | Both are statuses. Both have a button that can carry a label and be pressed, have text that can show content, and have a button in a status. | Only this one has room for content in text. Only Toast has a status that can announce changes and show content, and has room for content in a status. |
| [ContextMenuForceMountTest](../rhodist-pilot-bits-ui/tests-contextmenuforcemounttest.md) | tests | Svelte | 75.6 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is a status and ContextMenuForceMountTest is a main. Only this one has a button in a status, text in a status and room for content in text. Only ContextMenuForceMountTest has a button that can show content, and has text in a main and a button in a main. |
| [ContextMenuTest](../rhodist-pilot-bits-ui/tests-contextmenutest.md) | tests | Svelte | 75.0 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is a status and ContextMenuTest is a main. Only this one has a button in a status, text in a status and room for content in text. Only ContextMenuTest has a button that can show content, and has text in a main and a button in a main. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
