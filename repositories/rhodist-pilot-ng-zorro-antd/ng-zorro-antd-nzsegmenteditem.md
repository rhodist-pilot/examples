---
name: NzSegmentedItem
repository: rhodist-pilot/ng-zorro-antd
source: components/segmented/segmented-item.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 66.77
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - form field name
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - interaction tests
  - labels from page
  - loading state handling
  - null tolerance
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NzSegmentedItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSegmentedItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSegmentedItem"]{0.6316, 1.0000, 0.9000, 0.0000, 0.3385, 0.5952, 0.9167, 1.0000, 0.2500, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzValue, nzIcon, nzDisabled. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 81.1 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 45629 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._
- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzSegmentedItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSegmentedItem: [0.93, 0.50] radius: 8, color: #1a7f37
    NzRadio: [0.58, 0.53]
    BodyRadio: [0.51, 0.41]
    Radio: [0.51, 0.54]
    RadioButton: [0.51, 0.56]
    RadioGroupItemTrigger: [0.50, 0.61]
    ConfiguredRadioButton: [0.41, 0.51]
    SegmentedControl.Item: [0.41, 0.73]
    RadioButtonContentSideExample: [0.40, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzRadio](ng-zorro-antd-nzradio.md) | ng-zorro-antd | Angular | 68.8 | Both are radio buttons. Both have a radio button that can work in a form, be disabled and be on or off, and have text that can show content. | Only this one can be selected and appear only sometimes, and has text that can respond to keys. Only NzRadio has a radio button that can take focus when shown. |
| [BodyRadio](../rhodist-pilot-naive-ui/naive-ui-bodyradio.md) | naive-ui | Vue | 61.4 | Both are radio buttons. Both have a radio button that can work in a form, be disabled and be on or off, and have a radio button in text. | Only this one can be selected, and has text that can respond to keys and be pressed. Only BodyRadio has a radio button that can hold a value, react to focus and change a value. |
| [Radio](../rhodist-pilot-naive-ui/naive-ui-radio.md) | naive-ui | Vue | 69.1 | Both are radio buttons. Both have a radio button that can work in a form, be disabled and be on or off, and have a radio button in text. | Only this one can be selected, and has text that can respond to keys and be pressed. Only Radio has a radio button that can hold a value, react to focus and change a value. |
| [RadioButton](../rhodist-pilot-naive-ui/naive-ui-radiobutton.md) | naive-ui | Vue | 70.2 | Both are radio buttons. Both have a radio button that can work in a form, be disabled and be on or off, and have a radio button in text. | Only this one can be selected, and has text that can respond to keys and be pressed. Only RadioButton has a radio button that can hold a value, react to focus and change a value. |
| [RadioGroupItemTrigger](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroupitemtrigger.md) | @radix-ui/react-radio-group | React | 73.3 | Both are radio buttons. Both have a radio button that can be disabled and be on or off, and have text that can respond to keys and be pressed. | Only this one can be selected, has a radio button that can work in a form, and has room for content in text. Only RadioGroupItemTrigger has a radio button that can hold a value, be pressed and change a value. |
| [ConfiguredRadioButton](../rhodist-pilot-spark-android/spark-catalog-configuredradiobutton.md) | spark-catalog | Jetpack Compose | 67.4 | Both are radio buttons. Both can be selected, have a radio button that can be disabled and be on or off, and have text that can show content. | Only this one has a radio button that can work in a form, and has text that can respond to keys and be pressed. Only ConfiguredRadioButton has a radio button that can be marked invalid, be pressed and change a value. |
| [SegmentedControl.Item](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-item.md) | @spark-ui/components | React | 80.7 | Both are radio buttons. Both can work in a form, have a radio button that can be disabled and be on or off, and have text that can show content. | Only this one can be selected, and has text that can respond to keys and be pressed. Only SegmentedControl.Item has a radio button that can take focus, be pressed and change a value. |
| [RadioButtonContentSideExample](../rhodist-pilot-spark-android/spark-catalog-radiobuttoncontentsideexample.md) | spark-catalog | Jetpack Compose | 65.8 | Both are radio buttons. Both can be selected, have a radio button that can be disabled and be on or off, and have text that can show content. | Only this one has a radio button that can work in a form, and has text that can respond to keys and be pressed. Only RadioButtonContentSideExample has a radio button that can be marked invalid, be pressed and change a value. |
