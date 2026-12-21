---
name: ResizableTextArea
repository: react-component/input
source: es/ResizableTextArea.js
framework: React
written or installed: installed
owner: none
score: 75.94
findings:
  - component description
  - composed content
  - few inputs
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - tree shakability
very similar components:
  - Component
  - TableColumnResizer
component version: 1.4.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ResizableTextArea

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ResizableTextArea
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ResizableTextArea"]{1.0000, 1.0000, 0.8143, 0.0000, 0.6667, 0.9375, 1.0000, 0.3077, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, prefixCls, className, style, autoSize, onPressEnter, onResize, classNames, styles, defaultValue, disabled, onChange, onInternalAutoSize. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 47.5 KB of code from outside its repository, most of it from @rc-component/util, react-is, @rc-component/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 15. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `ResizableTextArea.js:1`: '\_extends' is a function.
  - `ResizableTextArea.js:62`: React Hook useLayoutEffect has a missing dependency: 'startResize'
  - `ResizableTextArea.js:69`: React Hook useLayoutEffect has missing dependencies: 'maxRows', and 'minRows'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ResizeObserver"] --> c["ResizableTextArea"]
  c --> u0["TextArea"]
```

**Components built on ResizableTextArea**

- [TextArea](rc-component-input-textarea.md)

## Similarity

```mermaid
quadrantChart
    title ResizableTextArea
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ResizableTextArea: [0.93, 0.50] radius: 8, color: #1a7f37
    Component: [0.75, 0.37]
    TableColumnResizer: [0.75, 0.33]
    Input: [0.60, 0.20]
    TextFieldMandatoryWithHelper: [0.60, 0.16]
    TextFieldUIView: [0.60, 0.48]
    TextFieldWithCounter: [0.60, 0.16]
    TextFieldWithState: [0.60, 0.16]
    NzCronExpressionInput: [0.57, 0.36]
```

The most similar is Component. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Component](../ankurk91-vue-flatpickr-component/vue-flatpickr-component-component.md) | vue-flatpickr-component | Vue | 67.9 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value. | Only this one has a text field that can show content. |
| [TableColumnResizer](../rhodist-pilot-spark-web/spark-ui-components-tablecolumnresizer.md) | @spark-ui/components | React | 65.6 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value. | Only this one has a text field that can show content. |
| [Input](../rhodist-pilot-headlessui/playground-react-input.md) | playground-react | React | 58.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can show content and be disabled. |
| [TextFieldMandatoryWithHelper](../rhodist-pilot-spark-android/spark-catalog-textfieldmandatorywithhelper.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can show content and be disabled. |
| [TextFieldUIView](../rhodist-pilot-spark-ios/spark-textfielduiview.md) | Spark | UIKit | 75.0 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can show content and be disabled. |
| [TextFieldWithCounter](../rhodist-pilot-spark-android/spark-catalog-textfieldwithcounter.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can show content and be disabled. |
| [TextFieldWithState](../rhodist-pilot-spark-android/spark-catalog-textfieldwithstate.md) | spark-catalog | Jetpack Compose | 55.5 | Both are text fields. Both have a text field that can change a value and hold a value. | Only this one has a text field that can show content and be disabled. |
| [NzCronExpressionInput](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcronexpressioninput.md) | ng-zorro-antd | Angular | 67.7 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value. | Only this one has a text field that can show content. Only NzCronExpressionInput has a text field that can work in a form and react to focus. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
