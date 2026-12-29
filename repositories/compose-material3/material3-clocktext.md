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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, state, value, autoSwitchToMinute. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 2020 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
