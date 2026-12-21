---
name: ClockText
repository: compose/material3
source: commonMain/androidx/compose/material3/TimePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 68.21
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - loading state handling
  - locale aware formatting
  - semantic elements
  - simple functions
  - small files
  - text overflow handling
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ClockText

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ClockText
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ClockText"]{0.7500, 1.0000, 0.9000, 0.0000, 0.4286, 0.5417, 1.0000, 0.5000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, state, value, autoSwitchToMinute. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 2020 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title ClockText
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ClockText: [0.93, 0.50] radius: 8, color: #1a7f37
    NzAlert: [0.40, 0.74]
    NzPageHeader: [0.35, 0.52]
    Combobox.ClearButton: [0.34, 0.72]
    InputGroup.ClearButton: [0.34, 0.74]
    TextareaGroup.ClearButton: [0.34, 0.61]
    Banner: [0.31, 0.42]
    ButtonNestedSlottable · repo/ssr-testing: [0.31, 0.27]
    ButtonNestedSlottable · repo/ssr-testing: [0.31, 0.27]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzAlert](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both can take focus and be pressed, and have text that can show content. | Only NzAlert can appear only sometimes. Not found in either: what it is for. |
| [NzPageHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both can take focus and be pressed, and have text that can show content. | Only NzPageHeader can appear only sometimes. Not found in either: what it is for. |
| [Combobox.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both can take focus and be pressed, and have text that can show content. | Only Combobox.ClearButton can appear only sometimes, has an icon that can show content, and has an icon in a button. Not found in this one: what it is for. |
| [InputGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-inputgroup-clearbutton.md) | @spark-ui/components | React | 82.4 | Both can take focus and be pressed, and have text that can show content. | Only InputGroup.ClearButton can appear only sometimes, has an icon that can show content, and has an icon in a button. Not found in this one: what it is for. |
| [TextareaGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-textareagroup-clearbutton.md) | @spark-ui/components | React | 74.7 | Both can take focus and be pressed, and have text that can show content. | Only TextareaGroup.ClearButton can appear only sometimes, has an icon that can show content, and has an icon in a button. Not found in this one: what it is for. |
| [Banner](../rhodist-pilot-known-components/acmebanner-banner.md) | AcmeBanner | SwiftUI | 63.1 | Both can be pressed, and have text that can show content. | Only this one can take focus. Not found in either: what it is for. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both can be pressed, and have text that can show content. | Only this one can take focus. Not found in this one: what it is for. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both can be pressed, and have text that can show content. | Only this one can take focus. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
