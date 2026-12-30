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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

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
