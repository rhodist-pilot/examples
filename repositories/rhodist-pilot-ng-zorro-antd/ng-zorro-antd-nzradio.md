---
name: NzRadio
repository: rhodist-pilot/ng-zorro-antd
source: components/radio/radio.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 68.83
findings:
  - accessibility tests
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
rhodist version: source-253f0ffe9790
---

# NzRadio

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzRadio
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzRadio"]{0.5625, 1.0000, 0.7000, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzValue, nzDisabled, nzAutoFocus, nz-radio-button. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._
- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 84.8 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 41.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: nzDisabled, nzAutoFocus, nz-radio-button. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzRadio
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzRadio: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSegmentedItem: [0.58, 0.47]
    BodyRadio: [0.49, 0.38]
    Radio: [0.49, 0.50]
    RadioButton: [0.49, 0.52]
    SegmentedControl.Item: [0.42, 0.70]
    RadioGroupItemBubbleInput: [0.42, 0.57]
    RadioBubbleInput: [0.42, 0.47]
    RadioGroupItemTrigger: [0.38, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzSegmentedItem](ng-zorro-antd-nzsegmenteditem.md) | ng-zorro-antd | Angular | 66.8 | Both are radio buttons. Both have a radio button that can work in a form, be disabled and be on or off, and have text that can show content. | Only this one has a radio button that can take focus when shown. Only NzSegmentedItem can be selected and appear only sometimes, and has text that can respond to keys. |
| [BodyRadio](../rhodist-pilot-naive-ui/naive-ui-bodyradio.md) | naive-ui | Vue | 61.4 | Both are radio buttons. Both have a radio button that can work in a form, be disabled and be on or off, and have a radio button in text. | Only this one can be pressed, has a radio button that can take focus when shown, and has text that can show content. Only BodyRadio has a radio button that can hold a value, react to focus and change a value. |
| [Radio](../rhodist-pilot-naive-ui/naive-ui-radio.md) | naive-ui | Vue | 69.1 | Both are radio buttons. Both have a radio button that can work in a form, be disabled and be on or off, and have a radio button in text. | Only this one can be pressed, has a radio button that can take focus when shown, and has text that can show content. Only Radio has a radio button that can hold a value, react to focus and change a value. |
| [RadioButton](../rhodist-pilot-naive-ui/naive-ui-radiobutton.md) | naive-ui | Vue | 70.2 | Both are radio buttons. Both have a radio button that can work in a form, be disabled and be on or off, and have a radio button in text. | Only this one can be pressed, has a radio button that can take focus when shown, and has text that can show content. Only RadioButton has a radio button that can hold a value, react to focus and change a value. |
| [SegmentedControl.Item](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-item.md) | @spark-ui/components | React | 80.7 | Both are radio buttons. Both can work in a form, have a radio button that can be disabled and be on or off, and have text that can show content. | Only this one has a radio button that can take focus when shown, and has a radio button in text. Only SegmentedControl.Item has a radio button that can show content, take focus and change a value. |
| [RadioGroupItemBubbleInput](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroupitembubbleinput.md) | @radix-ui/react-radio-group | React | 73.3 | Both are radio buttons. Both can be pressed, and have a radio button that can work in a form, be disabled and be on or off. | Only this one has a radio button that can take focus when shown, and has text that can show content. Only RadioGroupItemBubbleInput has a radio button that can be hidden, be required and hold a value. Not found in RadioGroupItemBubbleInput: what it is made of. |
| [RadioBubbleInput](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiobubbleinput.md) | @radix-ui/react-radio-group | React | 67.1 | Both are radio buttons. Both can be pressed, and have a radio button that can work in a form, be disabled and be on or off. | Only this one has a radio button that can take focus when shown, and has text that can show content. Only RadioBubbleInput has a radio button that can be hidden, be required and hold a value. Not found in RadioBubbleInput: what it is made of. |
| [RadioGroupItemTrigger](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroupitemtrigger.md) | @radix-ui/react-radio-group | React | 73.3 | Both are radio buttons. Both can be pressed, have a radio button that can be disabled and be on or off, and have text that can show content. | Only this one has a radio button that can take focus when shown and work in a form. Only RadioGroupItemTrigger has a radio button that can hold a value, show content and change a value. |
