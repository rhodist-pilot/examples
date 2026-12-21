---
name: Check
repository: rhodist-pilot/spark-web
source: packages/icons/src/icons/Check.tsx
framework: React
written or installed: written
owner: none
score: 61.91
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - no raw markup
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Check

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Check
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["Check"]{1.0000, 0.5000, 0.1000, 0.0000, 1.0000, 1.0000, 1.0000, 0.3750, 0.8261}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Security

- **Raw markup.** Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Check"] --> u0["A11yTextarea"]
  c --> u1["A11yVisuallyHidden"]
  c --> u2["Callout"]
  c --> u3["Combobox.ItemIndicator"]
  c --> u4["Dropdown.ItemIndicator"]
  c --> u5["FormField.StateMessage"]
  c --> u6["Menu.CheckboxItem"]
  c --> u7["Menu.RadioItem"]
  c --> u8["ProgressTracker.StepIndicator"]
```

**Components built on Check**

- [A11yTextarea](spark-a11ytextarea.md)
- [A11yVisuallyHidden](spark-a11yvisuallyhidden.md)
- [Callout](spark-callout.md)
- [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md)
- [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md)
- [FormField.StateMessage](spark-ui-components-formfield-statemessage.md)
- [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md)
- [Menu.RadioItem](spark-ui-components-menu-radioitem.md)
- [ProgressTracker.StepIndicator](spark-ui-components-progresstracker-stepindicator.md)

## Similarity

```mermaid
quadrantChart
    title Check
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Check: [0.93, 0.50] radius: 8, color: #1a7f37
    Accessibility: [0.49, 0.85]
    Accessibility16Filled: [0.49, 0.81]
    Accessibility16Regular: [0.49, 0.81]
    Accessibility20Filled: [0.49, 0.81]
    Accessibility20Regular: [0.49, 0.81]
    Accessibility24Filled: [0.49, 0.81]
    Accessibility24Regular: [0.49, 0.81]
    Accessibility28Filled: [0.49, 0.81]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accessibility](../07akioni-xicons/a/vicons-ionicons5-accessibility.md) | @vicons/ionicons5 | Vue | 82.9 | Both are icons. Both have an icon that can show content and draw a picture. | — |
| [Accessibility16Filled](../microsoft-fluentui-system-icons/ac/es-accessibility16filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can show content and draw a picture. | — |
| [Accessibility16Regular](../microsoft-fluentui-system-icons/ac/es-accessibility16regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can show content and draw a picture. | — |
| [Accessibility20Filled](../microsoft-fluentui-system-icons/ac/es-accessibility20filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can show content and draw a picture. | — |
| [Accessibility20Regular](../microsoft-fluentui-system-icons/ac/es-accessibility20regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can show content and draw a picture. | — |
| [Accessibility24Filled](../microsoft-fluentui-system-icons/ac/es-accessibility24filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can show content and draw a picture. | — |
| [Accessibility24Regular](../microsoft-fluentui-system-icons/ac/es-accessibility24regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can show content and draw a picture. | — |
| [Accessibility28Filled](../microsoft-fluentui-system-icons/ac/es-accessibility28filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both have an icon that can show content and draw a picture. | — |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
