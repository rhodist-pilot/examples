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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, prefixCls, className, style, autoSize, onPressEnter, onResize, classNames, styles, defaultValue, disabled, onChange, onInternalAutoSize. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 9 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 47.5 KB of code from outside its repository, mostly from @rc-component/util, react-is, @rc-component/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ResizableTextArea.js:1`: '\_extends' is a function.
  - `ResizableTextArea.js:62`: React Hook useLayoutEffect has a missing dependency: 'startResize'
  - `ResizableTextArea.js:69`: React Hook useLayoutEffect has missing dependencies: 'maxRows', and 'minRows'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
