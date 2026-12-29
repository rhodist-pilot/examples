---
name: NzCheckbox
repository: rhodist-pilot/ng-zorro-antd
source: components/checkbox/checkbox.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 73.1
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - form field name
  - import hygiene
  - input documentation
  - labels from page
  - loading state handling
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzCheckbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCheckbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzCheckbox"]{0.5625, 1.0000, 0.8333, 0.0000, 0.8000, 0.5952, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onNzCheckedChange, nzValue, nzAutoFocus, nzDisabled, nzIndeterminate, nzChecked, nzId, nzName. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._
- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 84.8 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 41.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: nzAutoFocus, nzDisabled, nzIndeterminate, nzChecked. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzCheckbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCheckbox: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox · acme/react: [0.51, 0.36]
    WaCheckbox: [0.50, 0.52]
    CheckboxBubbleInput: [0.49, 0.39]
    SwitchBubbleInput: [0.49, 0.40]
    Checkbox · material3: [0.49, 0.67]
    Checkbox · spark: [0.49, 0.82]
    SparkCheckbox: [0.49, 0.64]
    Standalone: [0.49, 0.82]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Checkbox · @acme/react](../rhodist-pilot-acme-design-system/acme-react-checkbox.md) | @acme/react | React | 64.8 | Both are checkboxes. Both have a checkbox that can be disabled, change a value and be on or off, and have text that can show content. | Only this one can be pressed, and has a checkbox that can take focus when shown and work in a form. |
| [WaCheckbox](../rhodist-pilot-webawesome/awesome-me-webawesome-wacheckbox.md) | @awesome.me/webawesome | Lit | 74.2 | Both are checkboxes. Both have a checkbox that can work in a form, be disabled and be on or off, and have text that can show content. | Only this one has a checkbox that can take focus when shown and change a value. Only WaCheckbox has a checkbox that can carry a description, be required and carry a label. |
| [CheckboxBubbleInput](../rhodist-pilot-primitives/radix-ui-react-checkbox-checkboxbubbleinput.md) | @radix-ui/react-checkbox | React | 66.2 | Both are checkboxes. Both have a checkbox that can work in a form, be disabled, change a value and be on or off. | Only this one has a checkbox that can take focus when shown, and has text that can show content. Only CheckboxBubbleInput has a checkbox that can be required, be hidden and hold a value. Not found in CheckboxBubbleInput: what it is made of. |
| [SwitchBubbleInput](../rhodist-pilot-primitives/radix-ui-react-switch-switchbubbleinput.md) | @radix-ui/react-switch | React | 67.0 | Both are checkboxes. Both have a checkbox that can work in a form, be disabled, change a value and be on or off. | Only this one has a checkbox that can take focus when shown, and has text that can show content. Only SwitchBubbleInput has a checkbox that can be required, be hidden and hold a value. Not found in SwitchBubbleInput: what it is made of. |
| [Checkbox · material3](../compose-material3/material3-checkbox.md) | material3 | Jetpack Compose | 83.6 | Both are checkboxes. Both can be pressed, and have a checkbox that can be disabled, change a value and be on or off. | Only this one has a checkbox that can take focus when shown and work in a form, and has text that can show content. |
| [Checkbox · spark](../rhodist-pilot-spark-android/spark-checkbox.md) | spark | Jetpack Compose | 92.6 | Both are checkboxes. Both can be pressed, and have a checkbox that can be disabled, change a value and be on or off. | Only this one has a checkbox that can take focus when shown and work in a form, and has text that can show content. |
| [SparkCheckbox](../rhodist-pilot-spark-android/spark-sparkcheckbox.md) | spark | Jetpack Compose | 81.6 | Both are checkboxes. Both can be pressed, and have a checkbox that can be disabled, change a value and be on or off. | Only this one has a checkbox that can take focus when shown and work in a form, and has text that can show content. |
| [Standalone](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) | spark | Jetpack Compose | 92.3 | Both are checkboxes. Both can be pressed, and have a checkbox that can be disabled, change a value and be on or off. | Only this one has a checkbox that can take focus when shown and work in a form, and has text that can show content. |
