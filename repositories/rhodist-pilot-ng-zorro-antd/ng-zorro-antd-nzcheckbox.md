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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onNzCheckedChange, nzValue, nzAutoFocus, nzDisabled, nzIndeterminate, nzChecked, nzId, nzName. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._
- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 84.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 41009 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: nzAutoFocus, nzDisabled, nzIndeterminate, nzChecked. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
