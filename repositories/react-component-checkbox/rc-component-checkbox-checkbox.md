---
name: Checkbox
repository: react-component/checkbox
source: es/index.js
framework: React
written or installed: installed
owner: none
score: 78.46
findings:
  - component description
  - composed content
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - tree shakability
very similar components: none
component version: 2.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Checkbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Checkbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Checkbox"]{1.0000, 1.0000, 0.9107, 0.0000, 0.6667, 0.9167, 1.0000, 0.5556, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, onChange, className, style, checked, disabled, defaultChecked, type, title. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 2.2 KB of code from outside its repository, most of it from @rc-component/util, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `index.js:1`: '\_extends' is a function.

## Similarity

```mermaid
quadrantChart
    title Checkbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Checkbox: [0.93, 0.50] radius: 8, color: #1a7f37
    Component: [0.51, 0.32]
    TableColumnResizer: [0.51, 0.29]
    ResizableTextArea: [0.47, 0.46]
    InputForm: [0.45, 0.60]
    ColorPreview: [0.44, 0.28]
    ShakeErrorExample: [0.44, 0.06]
    NzSelectSearch: [0.44, 0.33]
    Input: [0.43, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Component](../ankurk91-vue-flatpickr-component/vue-flatpickr-component-component.md) | vue-flatpickr-component | Vue | 67.9 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value. | Only this one has a text field that can be on or off, has text that can carry a label, and has a text field in text. Only Component has a text field. |
| [TableColumnResizer](../rhodist-pilot-spark-web/spark-ui-components-tablecolumnresizer.md) | @spark-ui/components | React | 65.6 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value. | Only this one has a text field that can be on or off, has text that can carry a label, and has a text field in text. Only TableColumnResizer has a text field. |
| [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) | @rc-component/input | React | 75.9 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value. | Only this one has a text field that can be on or off, has text that can carry a label, and has a text field in text. Only ResizableTextArea has a text field that can show content. |
| [InputForm](../rhodist-pilot-spark-android/spark-inputform.md) | spark | Jetpack Compose | 84.7 | Both are text fields. Both can carry a label, and have a text field that can be disabled, change a value and hold a value. | Only this one has a text field that can be on or off, has text that can carry a label, and has a text field in text. Only InputForm has an image that can show an image or media and carry a label, and has text that can show content. |
| [ColorPreview](../rhodist-pilot-naive-ui/naive-ui-colorpreview.md) | naive-ui | Vue | 65.5 | Both are text fields. Both have a text field that can change a value and hold a value, and have text. | Only this one has a text field that can be on or off and be disabled, and has text that can carry a label. Only ColorPreview has a text field. |
| [ShakeErrorExample](../rhodist-pilot-spark-android/spark-catalog-shakeerrorexample.md) | spark-catalog | Jetpack Compose | 52.3 | Both are text fields. Both have a text field that can change a value and hold a value, and have text. | Only this one has a text field that can be on or off and be disabled, and has text that can carry a label. Only ShakeErrorExample has a text field. |
| [NzSelectSearch](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzselectsearch.md) | ng-zorro-antd | Angular | 68.3 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value. | Only this one has a text field that can be on or off, has text that can carry a label, and has a text field in text. Only NzSelectSearch has a text field that can suggest entries and take focus when shown. |
| [Input](../rhodist-pilot-spark-android/spark-input.md) | spark | Jetpack Compose | 85.9 | Both are text fields. Both can carry a label, and have a text field that can be disabled, change a value and hold a value. | Only this one has a text field that can be on or off, has text that can carry a label, and has a text field in text. Only Input has an image that can show an image or media and carry a label, and has text that can show content. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
