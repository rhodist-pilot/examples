---
name: Banner
repository: rhodist-pilot/known-components
source: feature-rhodist-ignore/src/Banner/Banner.vue
framework: Vue
written or installed: written
owner: none
score: 83.45
findings:
  - composed content
  - edge case coverage
  - semantic elements
  - test existence
  - translatable text
very similar components: none
component version: 1.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Banner

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Banner
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Banner"]{0.9464, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.5000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Banner
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Banner · fixture/feature-rhodist-ignore: [0.93, 0.50] radius: 8, color: #1a7f37
    Banner · vendor/ui-kit: [0.69, 0.38]
    Toast: [0.51, 0.54]
    SandpackPreview · codesandbox/sandpack-react: [0.44, 0.24]
    SandpackPreview · codesandbox/sandpack-react: [0.44, 0.24]
    Avatar.OnlineBadge: [0.42, 0.48]
    DemoCodeContainer: [0.42, 0.14]
    DemoCodeTabs: [0.42, 0.22]
    Chip: [0.42, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Banner · @vendor/ui-kit](../vendor-ui-kit/vendor-ui-kit-banner.md) | @vendor/ui-kit | React | 76.1 | Both are statuses. Both have a button that can carry a label and be pressed, have text that can show content, and have a button in a status. | Only this one has a status that can carry a label. Only Banner · @vendor/ui-kit has room for content in text. |
| [Toast](fixture-feature-vue-imported-props-toast.md) | @fixture/feature-vue-imported-props | Vue | 86.1 | Both are statuses. Both have a button that can carry a label and be pressed, have text that can show content, and have a button in a status. | Only this one has a status that can carry a label. Only Toast has a status that can announce changes and show content, and has room for content in a status. |
| [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md) | @codesandbox/sandpack-react | React | 68.1 | Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only this one has text that can show content, and has a button in a status and text in a status. Only SandpackPreview · @codesandbox/sandpack-react has a button and room for content. Not found in SandpackPreview · @codesandbox/sandpack-react: what it is for. |
| [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackpreview.md) | @codesandbox/sandpack-react | React | 68.1 | Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only this one has text that can show content, and has a button in a status and text in a status. Only SandpackPreview · @codesandbox/sandpack-react has a button and room for content. Not found in SandpackPreview · @codesandbox/sandpack-react: what it is for. |
| [Avatar.OnlineBadge](../rhodist-pilot-spark-web/spark-ui-components-avatar-onlinebadge.md) | @spark-ui/components | React | 82.3 | Both are statuses. Both can appear only sometimes and show content, and have a status that can carry a label. | Only this one has a button that can carry a label and be pressed, and has text that can show content. Only Avatar.OnlineBadge has a status that can show content. |
| [DemoCodeContainer](../rhodist-pilot-bits-ui/docs-democodecontainer.md) | docs | Svelte | 62.0 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a status that can carry a label, and has a button in a status. Only DemoCodeContainer has a button, text and room for content. Not found in DemoCodeContainer: what it is for. |
| [DemoCodeTabs](../rhodist-pilot-bits-ui/docs-democodetabs.md) | docs | Svelte | 66.5 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a status that can carry a label, and has a button in a status. Only DemoCodeTabs has a button, text and room for content. Not found in DemoCodeTabs: what it is for. |
| [Chip](fixture-feature-vue-indirection-chip.md) | @fixture/feature-vue-indirection | Vue | 88.2 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | This one is a status and Chip is text. Only this one has a status that can carry a label, and has a button in a status and text in a status. Only Chip has a button in text and room for content in text. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
