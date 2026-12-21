---
name: Unauthorized
repository: rhodist-pilot/ant-design
source: components/result/unauthorized.tsx
framework: React
written or installed: written
owner: none
score: 71.35
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Unauthorized

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Unauthorized
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Unauthorized"]{1.0000, 0.5000, 0.3000, 0.7400, 0.5000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling.

### Findings

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Unauthorized
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Unauthorized: [0.93, 0.50] radius: 8, color: #1a7f37
    ChangePriority: [0.20, 0.34]
    MobileMenuIcon: [0.20, 0.39]
    Remove: [0.20, 0.46]
    StopLoadingIcon: [0.20, 0.38]
    Accessibility: [0.20, 0.69]
    Accessibility16Filled: [0.20, 0.65]
    Accessibility16Regular: [0.20, 0.65]
    Accessibility20Filled: [0.20, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ChangePriority](../rhodist-pilot-bits-ui/docs-changepriority.md) | docs | Svelte | 61.5 | Both are icons. Both can draw a picture, and have an icon. | — |
| [MobileMenuIcon](../rhodist-pilot-bits-ui/docs-mobilemenuicon.md) | docs | Svelte | 64.8 | Both are icons. Both can draw a picture, and have an icon. | — |
| [Remove](../rhodist-pilot-naive-ui/naive-ui-remove.md) | naive-ui | Vue | 68.9 | Both are icons. Both can draw a picture, and have an icon. | — |
| [StopLoadingIcon](../ant-design-x/ant-design-x-stoploadingicon.md) | @ant-design/x | React | 64.2 | Both are icons. Both can draw a picture, and have an icon. | Only StopLoadingIcon can show content. |
| [Accessibility](../07akioni-xicons/a/vicons-ionicons5-accessibility.md) | @vicons/ionicons5 | Vue | 82.9 | Both are icons. Both can draw a picture, and have an icon. | Only Accessibility has an icon that can show content. |
| [Accessibility16Filled](../microsoft-fluentui-system-icons/ac/es-accessibility16filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can draw a picture, and have an icon. | Only Accessibility16Filled has an icon that can show content. |
| [Accessibility16Regular](../microsoft-fluentui-system-icons/ac/es-accessibility16regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can draw a picture, and have an icon. | Only Accessibility16Regular has an icon that can show content. |
| [Accessibility20Filled](../microsoft-fluentui-system-icons/ac/es-accessibility20filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can draw a picture, and have an icon. | Only Accessibility20Filled has an icon that can show content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
