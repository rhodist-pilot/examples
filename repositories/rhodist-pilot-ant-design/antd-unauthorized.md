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
rhodist version: source-104857db1256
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

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
