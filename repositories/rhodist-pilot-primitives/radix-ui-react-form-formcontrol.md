---
name: FormControl
repository: rhodist-pilot/primitives
source: packages/react/form/src/form.tsx
framework: React
written or installed: written
owner: none
score: 75.44
findings:
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - few todos
  - form integration
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FormControl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FormControl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["FormControl"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7692, 0.7857, 0.7550, 1.0000, 0.2500, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeForm, name, id, aria-describedby. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 21. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 627 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `form.tsx:74`: Empty fallbacks in spreads are unnecessary
  - `form.tsx:119`: Empty fallbacks in spreads are unnecessary

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.input"] --> c["FormControl"]
```

## Similarity

```mermaid
quadrantChart
    title FormControl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FormControl: [0.93, 0.50] radius: 8, color: #1a7f37
    Input · spark-ui/components: [0.60, 0.59]
    SliderBubbleInput: [0.56, 0.44]
    Textarea: [0.55, 0.60]
    FieldControl: [0.51, 0.64]
    Input · base-ui/react: [0.51, 0.57]
    NzCronExpressionInput: [0.50, 0.37]
    Field: [0.50, 0.72]
    Combobox.Input: [0.49, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Input · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-input.md) | @spark-ui/components | React | 80.7 | Both are text fields. Both have a text field that can work in a form, carry a description, be marked invalid and change a value. | Only this one has a text field that can carry a label. Only Input · @spark-ui/components has a text field that can be required, respond to keys and be read-only. |
| [SliderBubbleInput](radix-ui-react-slider-sliderbubbleinput.md) | @radix-ui/react-slider | React | 71.9 | Both are text fields. Both have a text field that can work in a form, change a value and hold a value. | Only this one has a text field that can carry a label, carry a description and be marked invalid. |
| [Textarea](../rhodist-pilot-spark-web/spark-ui-components-textarea.md) | @spark-ui/components | React | 81.1 | Both are text fields. Both have a text field that can work in a form, carry a description, be marked invalid and change a value. | Only this one has a text field that can carry a label. Only Textarea has a text field that can be required, show content and set how many lines it shows. |
| [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) | @base-ui/react | React | 84.0 | Both are text fields. Both have a text field that can carry a label, work in a form, change a value and hold a value. | Only this one has a text field that can carry a description and be marked invalid. Only FieldControl has a text field that can take focus when shown, respond to keys and react to focus. |
| [Input · @base-ui/react](../mui-base-ui/base-ui-react-input.md) | @base-ui/react | React | 79.8 | Both are text fields. Both have a text field that can carry a label, work in a form, change a value and hold a value. | Only this one has a text field that can carry a description and be marked invalid. Only Input · @base-ui/react has a text field that can take focus when shown, respond to keys and react to focus. |
| [NzCronExpressionInput](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcronexpressioninput.md) | ng-zorro-antd | Angular | 67.7 | Both are text fields. Both have a text field that can work in a form, change a value and hold a value. | Only this one has a text field that can carry a label, carry a description and be marked invalid. Only NzCronExpressionInput has a text field that can react to focus and be disabled. |
| [Field](../rhodist-pilot-known-components/fixture-feature-lit-base-class-field.md) | @fixture/feature-lit-base-class | Lit | 88.7 | Both are text fields. Both have a text field that can carry a description, be marked invalid, change a value and hold a value. | Only this one has a text field that can carry a label and work in a form. Only Field has a text field that can react to focus, show a hint and be disabled. |
| [Combobox.Input](../rhodist-pilot-spark-web/spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can carry a label, carry a description, be marked invalid and change a value. | Only this one has a text field that can work in a form. Only Combobox.Input has a text field that can be pressed, respond to keys and react to focus. |
