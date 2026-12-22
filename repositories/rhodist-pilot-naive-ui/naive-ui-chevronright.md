---
name: ChevronRight
repository: rhodist-pilot/naive-ui
source: src/_internal/icons/ChevronRight.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 68.91
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ChevronRight

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ChevronRight
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["ChevronRight"]{1.0000, 1.0000, 0.1000, 0.0000, 0.5000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["ChevronRight"] --> u0["Calendar"]
  c --> u1["CascaderOption"]
  c --> u2["CollapseItem"]
  c --> u3["DropdownOption"]
  c --> u4["ExpandTrigger"]
  c --> u5["TabsButton"]
  c --> u6["ToggleButton"]
  c --> u7["Transfer"]
```

**Components built on ChevronRight**

- [Calendar](naive-ui-calendar.md)
- [CascaderOption](naive-ui-cascaderoption.md)
- [CollapseItem](naive-ui-collapseitem.md)
- [DropdownOption](naive-ui-dropdownoption.md)
- [ExpandTrigger](naive-ui-expandtrigger.md)
- [TabsButton](naive-ui-tabsbutton.md)
- [ToggleButton](naive-ui-togglebutton.md)
- [Transfer](naive-ui-src-legacy-transfer-src-transfer-transfer.md)

## Similarity

```mermaid
quadrantChart
    title ChevronRight
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ChevronRight: [0.93, 0.50] radius: 8, color: #1a7f37
    ChangePriority: [0.30, 0.38]
    MobileMenuIcon: [0.30, 0.43]
    Remove: [0.30, 0.50]
    StopLoadingIcon: [0.30, 0.42]
    Accessibility: [0.28, 0.73]
    Accessibility16Filled: [0.28, 0.69]
    Accessibility16Regular: [0.28, 0.69]
    Accessibility20Filled: [0.28, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ChangePriority](../rhodist-pilot-bits-ui/docs-changepriority.md) | docs | Svelte | 61.5 | Both are icons. Both have an icon that can draw a picture. | — |
| [MobileMenuIcon](../rhodist-pilot-bits-ui/docs-mobilemenuicon.md) | docs | Svelte | 64.8 | Both are icons. Both have an icon that can draw a picture. | — |
| [Remove](naive-ui-remove.md) | naive-ui | Vue | 68.9 | Both are icons. Both have an icon that can draw a picture. | — |
| [StopLoadingIcon](../ant-design-x/ant-design-x-stoploadingicon.md) | @ant-design/x | React | 64.2 | Both are icons. Both have an icon that can draw a picture. | Only StopLoadingIcon can show content. |
| [Accessibility](../07akioni-xicons/a/vicons-ionicons5-accessibility.md) | @vicons/ionicons5 | Vue | 82.9 | Both are icons. Both have an icon that can draw a picture. | Only Accessibility has an icon that can show content. |
| [Accessibility16Filled](../microsoft-fluentui-system-icons/ac/es-accessibility16filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can draw a picture. | Only Accessibility16Filled has an icon that can show content. |
| [Accessibility16Regular](../microsoft-fluentui-system-icons/ac/es-accessibility16regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can draw a picture. | Only Accessibility16Regular has an icon that can show content. |
| [Accessibility20Filled](../microsoft-fluentui-system-icons/ac/es-accessibility20filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can draw a picture. | Only Accessibility20Filled has an icon that can show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
