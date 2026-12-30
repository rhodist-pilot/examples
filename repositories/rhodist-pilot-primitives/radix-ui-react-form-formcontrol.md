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
rhodist version: source-253f0ffe9790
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeForm, name, id, aria-describedby. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 21 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 627 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `form.tsx:74`: Empty fallbacks in spreads are unnecessary
  - `form.tsx:119`: Empty fallbacks in spreads are unnecessary

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
