---
name: MobileMenuIcon
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/navigation/mobile-menu-icon.svelte
framework: Svelte
written or installed: written
owner: none
score: 64.83
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# MobileMenuIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MobileMenuIcon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["MobileMenuIcon"]{1.0000, 0.7500, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: open. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["MobileMenuIcon"] --> u0["MobileNav"]
```

**Components built on MobileMenuIcon**

- [MobileNav](docs-mobilenav.md)

## Similarity

```mermaid
quadrantChart
    title MobileMenuIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MobileMenuIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    ChangePriority: [0.40, 0.44]
    Remove: [0.40, 0.57]
    StopLoadingIcon: [0.39, 0.49]
    Accessibility: [0.36, 0.80]
    Accessibility16Filled: [0.36, 0.76]
    Accessibility16Regular: [0.36, 0.76]
    Accessibility20Filled: [0.36, 0.76]
    Accessibility20Regular: [0.36, 0.76]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ChangePriority](docs-changepriority.md) | docs | Svelte | 61.5 | Both are icons. Both have an icon that can draw a picture. | — |
| [Remove](../rhodist-pilot-naive-ui/naive-ui-remove.md) | naive-ui | Vue | 68.9 | Both are icons. Both have an icon that can draw a picture. | — |
| [StopLoadingIcon](../ant-design-x/ant-design-x-stoploadingicon.md) | @ant-design/x | React | 64.2 | Both are icons. Both have an icon that can draw a picture. | Only StopLoadingIcon can show content. |
| [Accessibility](../07akioni-xicons/a/vicons-ionicons5-accessibility.md) | @vicons/ionicons5 | Vue | 82.9 | Both are icons. Both have an icon that can draw a picture. | Only Accessibility has an icon that can show content. |
| [Accessibility16Filled](../microsoft-fluentui-system-icons/ac/es-accessibility16filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can draw a picture. | Only Accessibility16Filled has an icon that can show content. |
| [Accessibility16Regular](../microsoft-fluentui-system-icons/ac/es-accessibility16regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can draw a picture. | Only Accessibility16Regular has an icon that can show content. |
| [Accessibility20Filled](../microsoft-fluentui-system-icons/ac/es-accessibility20filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can draw a picture. | Only Accessibility20Filled has an icon that can show content. |
| [Accessibility20Regular](../microsoft-fluentui-system-icons/ac/es-accessibility20regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can draw a picture. | Only Accessibility20Regular has an icon that can show content. |
