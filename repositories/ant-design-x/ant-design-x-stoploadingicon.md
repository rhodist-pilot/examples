---
name: StopLoadingIcon
repository: ant-design/x
source: es/sender/components/LoadingButton/StopLoading.js
framework: React
written or installed: installed
owner: none
score: 64.24
findings:
  - component description
  - composed content
  - element access
  - few runtime dependencies
  - input documentation
  - required input defaults
  - typed inputs
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# StopLoadingIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title StopLoadingIcon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["StopLoadingIcon"]{1.0000, 0.2500, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'className', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: className. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 2.2 KB of code from outside its repository, most of it from @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title StopLoadingIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    StopLoadingIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    Accessibility: [0.39, 0.81]
    Accessibility16Filled: [0.39, 0.77]
    Accessibility16Regular: [0.39, 0.77]
    Accessibility20Filled: [0.39, 0.77]
    Accessibility20Regular: [0.39, 0.77]
    Accessibility24Filled: [0.39, 0.77]
    Accessibility24Regular: [0.39, 0.77]
    Accessibility28Filled: [0.39, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accessibility](../07akioni-xicons/a/vicons-ionicons5-accessibility.md) | @vicons/ionicons5 | Vue | 82.9 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility has an icon that can show content. |
| [Accessibility16Filled](../microsoft-fluentui-system-icons/ac/es-accessibility16filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility16Filled has an icon that can show content. |
| [Accessibility16Regular](../microsoft-fluentui-system-icons/ac/es-accessibility16regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility16Regular has an icon that can show content. |
| [Accessibility20Filled](../microsoft-fluentui-system-icons/ac/es-accessibility20filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility20Filled has an icon that can show content. |
| [Accessibility20Regular](../microsoft-fluentui-system-icons/ac/es-accessibility20regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility20Regular has an icon that can show content. |
| [Accessibility24Filled](../microsoft-fluentui-system-icons/ac/es-accessibility24filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility24Filled has an icon that can show content. |
| [Accessibility24Regular](../microsoft-fluentui-system-icons/ac/es-accessibility24regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility24Regular has an icon that can show content. |
| [Accessibility28Filled](../microsoft-fluentui-system-icons/ac/es-accessibility28filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility28Filled has an icon that can show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
