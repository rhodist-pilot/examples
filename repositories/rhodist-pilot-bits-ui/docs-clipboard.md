---
name: Clipboard
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/examples/command/raycast/icons/clipboard.svelte
framework: Svelte
written or installed: written
owner: none
score: 61.5
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Clipboard

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Clipboard
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["Clipboard"]{1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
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
  c["Clipboard"] --> u0["RaycastCommand"]
```

**Components built on Clipboard**

- [RaycastCommand](docs-raycastcommand.md)

## Similarity

```mermaid
quadrantChart
    title Clipboard
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Clipboard: [0.93, 0.50] radius: 8, color: #1a7f37
    ChangePriority: [0.14, 0.50]
    MobileMenuIcon: [0.14, 0.56]
    Remove: [0.14, 0.62]
    StopLoadingIcon: [0.14, 0.55]
    Accessibility: [0.13, 0.86]
    Accessibility16Filled: [0.13, 0.81]
    Accessibility16Regular: [0.13, 0.81]
    Accessibility20Filled: [0.13, 0.81]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ChangePriority](docs-changepriority.md) | docs | Svelte | 61.5 | Both have an icon that can draw a picture. | Not found in this one: what it is for. |
| [MobileMenuIcon](docs-mobilemenuicon.md) | docs | Svelte | 64.8 | Both have an icon that can draw a picture. | Not found in this one: what it is for. |
| [Remove](../rhodist-pilot-naive-ui/naive-ui-remove.md) | naive-ui | Vue | 68.9 | Both have an icon that can draw a picture. | Not found in this one: what it is for. |
| [StopLoadingIcon](../ant-design-x/ant-design-x-stoploadingicon.md) | @ant-design/x | React | 64.2 | Both have an icon that can draw a picture. | Only StopLoadingIcon can show content. Not found in this one: what it is for. |
| [Accessibility](../07akioni-xicons/a/vicons-ionicons5-accessibility.md) | @vicons/ionicons5 | Vue | 82.9 | Both have an icon that can draw a picture. | Only Accessibility has an icon that can show content. Not found in this one: what it is for. |
| [Accessibility16Filled](../microsoft-fluentui-system-icons/ac/es-accessibility16filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon that can draw a picture. | Only Accessibility16Filled has an icon that can show content. Not found in this one: what it is for. |
| [Accessibility16Regular](../microsoft-fluentui-system-icons/ac/es-accessibility16regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon that can draw a picture. | Only Accessibility16Regular has an icon that can show content. Not found in this one: what it is for. |
| [Accessibility20Filled](../microsoft-fluentui-system-icons/ac/es-accessibility20filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon that can draw a picture. | Only Accessibility20Filled has an icon that can show content. Not found in this one: what it is for. |
