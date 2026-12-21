---
name: DisplaySeparator
repository: compose/material3
source: commonMain/androidx/compose/material3/TimePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 66.98
findings:
  - component description
  - composed content
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - loading state handling
  - simple functions
  - small files
  - text overflow handling
  - translatable text
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DisplaySeparator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DisplaySeparator
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DisplaySeparator"]{1.0000, 1.0000, 0.0000, 0.4286, 0.5417, 1.0000, 0.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier. _Effort: small._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 2020 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["DisplaySeparator"] --> u0["ClockDisplayNumbers"]
  c --> u1["TimeInputImpl"]
```

**Components built on DisplaySeparator**

- [ClockDisplayNumbers](material3-clockdisplaynumbers.md)
- [TimeInputImpl](material3-timeinputimpl.md)

## Similarity

```mermaid
quadrantChart
    title DisplaySeparator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DisplaySeparator: [0.93, 0.50] radius: 8, color: #1a7f37
    A11YLabel: [0.12, 0.61]
    AccordionDemo: [0.12, 0.29]
    AccordionDemoCustom: [0.12, 0.41]
    AccordionDemoCustomItem: [0.12, 0.33]
    AccordionDemoMultiple: [0.12, 0.41]
    AccordionDemoSingle: [0.12, 0.41]
    AccordionDemoTransitions: [0.12, 0.29]
    AlertDialog.Description: [0.12, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11YLabel](../rhodist-pilot-spark-ios/spark-a11ylabel.md) | Spark | UIKit | 73.7 | Both have text. | Not found in this one: what it is for. |
| [AccordionDemo](../rhodist-pilot-bits-ui/docs-accordiondemo.md) | docs | Svelte | 54.1 | Both have text. | Only AccordionDemo can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [AccordionDemoCustom](../rhodist-pilot-bits-ui/docs-accordiondemocustom.md) | docs | Svelte | 61.5 | Both have text. | Only AccordionDemoCustom can appear only sometimes, and has an icon that can be hidden and draw a picture. Not found in either: what it is for. |
| [AccordionDemoCustomItem](../rhodist-pilot-bits-ui/docs-accordiondemocustomitem.md) | docs | Svelte | 56.6 | Both have text. | Only AccordionDemoCustomItem can show content. Not found in either: what it is for. |
| [AccordionDemoMultiple](../rhodist-pilot-bits-ui/docs-accordiondemomultiple.md) | docs | Svelte | 61.5 | Both have text. | Only AccordionDemoMultiple can appear only sometimes, and has an icon that can be hidden and draw a picture. Not found in either: what it is for. |
| [AccordionDemoSingle](../rhodist-pilot-bits-ui/docs-accordiondemosingle.md) | docs | Svelte | 61.5 | Both have text. | Only AccordionDemoSingle can appear only sometimes, and has an icon that can be hidden and draw a picture. Not found in either: what it is for. |
| [AccordionDemoTransitions](../rhodist-pilot-bits-ui/docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both have text. | Only AccordionDemoTransitions can appear only sometimes and show content. Not found in either: what it is for. |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both have text. | Only AlertDialog.Description has text that can show content. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
