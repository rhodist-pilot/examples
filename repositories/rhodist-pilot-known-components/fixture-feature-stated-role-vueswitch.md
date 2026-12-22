---
name: VueSwitch
repository: rhodist-pilot/known-components
source: feature-stated-role/src/VueSwitch.vue
framework: Vue
written or installed: written
owner: none
score: 79.16
findings:
  - changelog
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - input documentation
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - Toggle · @base-ui/react
  - Toggle · @radix-ui/react-toggle
  - ToggleGroup.Toggle
component version: 1.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# VueSwitch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title VueSwitch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["VueSwitch"]{1.0000, 1.0000, 0.9286, 0.3333, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onUpdate:checked. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Primitive"] --> c["VueSwitch"]
```

## Similarity

```mermaid
quadrantChart
    title VueSwitch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    VueSwitch: [0.93, 0.50] radius: 8, color: #1a7f37
    Toggle · radix-ui/react-toggle: [0.81, 0.63]
    Toggle · base-ui/react: [0.78, 0.56]
    ToggleGroup.Toggle: [0.78, 0.55]
    Toggle · bits-ui: [0.69, 0.39]
    BaseAction: [0.53, 0.47]
    Button · docs: [0.53, 0.34]
    Button · playground-vue: [0.53, 0.26]
    Button · fixture/feature-react-composition: [0.53, 0.41]
```

The most similar is Toggle · @radix-ui/react-toggle. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Toggle · @radix-ui/react-toggle](../rhodist-pilot-primitives/radix-ui-react-toggle-toggle.md) | @radix-ui/react-toggle | React | 86.8 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only this one has room for content in a button. |
| [Toggle · @base-ui/react](../mui-base-ui/base-ui-react-toggle.md) | @base-ui/react | React | 82.7 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only this one has room for content in a button. Only Toggle · @base-ui/react can appear only sometimes. |
| [ToggleGroup.Toggle](../rhodist-pilot-spark-web/spark-ui-components-togglegroup-toggle.md) | @spark-ui/components | React | 82.0 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only this one has room for content in a button. Only ToggleGroup.Toggle can appear only sometimes. |
| [Toggle · bits-ui](../rhodist-pilot-bits-ui/bits-ui-toggle.md) | bits-ui | Svelte | 72.7 | Both are buttons. Both have a button that can stay pressed, show content and be pressed, and have room for content in a button. | Only Toggle · bits-ui can appear only sometimes, has a button that can be disabled, and has room for content. |
| [BaseAction](fixture-feature-rendered-by-tag-baseaction.md) | @fixture/feature-rendered-by-tag | Vue | 77.2 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can stay pressed. |
| [Button · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) | docs | Svelte | 69.7 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can stay pressed. |
| [Button · playground-vue](../rhodist-pilot-headlessui/playground-vue-button.md) | playground-vue | Vue | 64.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can stay pressed. |
| [Button · @fixture/feature-react-composition](fixture-feature-react-composition-button.md) | @fixture/feature-react-composition | React | 73.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can stay pressed. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
