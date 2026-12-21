---
name: Simple
repository: rhodist-pilot/ant-design
source: components/empty/simple.tsx
framework: React
written or installed: written
owner: none
score: 68.42
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Simple

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Simple
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Simple"]{1.0000, 0.5000, 0.3000, 0.5400, 0.5000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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
- **Bundle size.** The raw bundle is 39013 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 157.4 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, stylis. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6913 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Simple
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Simple: [0.93, 0.50] radius: 8, color: #1a7f37
    StopLoadingIcon: [0.31, 0.43]
    Accessibility: [0.29, 0.74]
    Accessibility16Filled: [0.29, 0.70]
    Accessibility16Regular: [0.29, 0.70]
    Accessibility20Filled: [0.29, 0.70]
    Accessibility20Regular: [0.29, 0.70]
    Accessibility24Filled: [0.29, 0.70]
    Accessibility24Regular: [0.29, 0.70]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [StopLoadingIcon](../ant-design-x/ant-design-x-stoploadingicon.md) | @ant-design/x | React | 64.2 | Both are icons. Both can show content, and have an icon that can draw a picture. | — |
| [Accessibility](../07akioni-xicons/a/vicons-ionicons5-accessibility.md) | @vicons/ionicons5 | Vue | 82.9 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility has an icon that can show content. |
| [Accessibility16Filled](../microsoft-fluentui-system-icons/ac/es-accessibility16filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility16Filled has an icon that can show content. |
| [Accessibility16Regular](../microsoft-fluentui-system-icons/ac/es-accessibility16regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility16Regular has an icon that can show content. |
| [Accessibility20Filled](../microsoft-fluentui-system-icons/ac/es-accessibility20filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility20Filled has an icon that can show content. |
| [Accessibility20Regular](../microsoft-fluentui-system-icons/ac/es-accessibility20regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility20Regular has an icon that can show content. |
| [Accessibility24Filled](../microsoft-fluentui-system-icons/ac/es-accessibility24filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility24Filled has an icon that can show content. |
| [Accessibility24Regular](../microsoft-fluentui-system-icons/ac/es-accessibility24regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can show content, and have an icon that can draw a picture. | Only Accessibility24Regular has an icon that can show content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
