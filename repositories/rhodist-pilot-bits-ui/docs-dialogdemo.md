---
name: DialogDemo
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/dialog-demo.svelte
framework: Svelte
written or installed: written
owner: none
score: 58.72
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - form integration
  - import hygiene
  - labels from page
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components:
  - AccordionDemoCheckoutSteps
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DialogDemo

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DialogDemo
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["DialogDemo"]{0.8125, 1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 6 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 6.8 KB of code from outside its repository, mostly from phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Dialog.Close"] --> c["DialogDemo"]
  p1["Dialog.Content"] --> c
  p2["Dialog.Description"] --> c
  p3["Dialog.Overlay"] --> c
  p4["Dialog.Portal"] --> c
  p5["Dialog.Root"] --> c
  p6["Dialog.Title"] --> c
  p7["Dialog.Trigger"] --> c
  p8["Label.Root"] --> c
  p9["LockKeyOpen"] --> c
  p10["2 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DialogDemo
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DialogDemo: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionDemoCheckoutSteps: [0.75, 0.55]
    Searchbar: [0.44, 0.64]
    SliderBubbleInput: [0.41, 0.72]
    RangeFields: [0.37, 0.47]
    TextFieldConfigurationItemView: [0.36, 0.85]
    Home · playground-react: [0.36, 0.31]
    NzCronExpressionInput: [0.36, 0.65]
    Home · playground-react: [0.36, 0.39]
```

The most similar is AccordionDemoCheckoutSteps. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionDemoCheckoutSteps](docs-accordiondemocheckoutsteps.md) | docs | Svelte | 61.8 | Both are text fields. Both have a text field that can work in a form and show a hint, and have text. | Only AccordionDemoCheckoutSteps has text that can show content, and has a heading. |
| [Searchbar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-searchbar.md) | ng-zorro-antd | Angular | 66.9 | Both are text fields. Both have a text field that can show a hint. | Only this one has a text field that can work in a form, and has text. Only Searchbar has a text field that can react to focus. |
| [SliderBubbleInput](../rhodist-pilot-primitives/radix-ui-react-slider-sliderbubbleinput.md) | @radix-ui/react-slider | React | 71.9 | Both are text fields. Both have a text field that can work in a form. | Only this one has a text field that can show a hint, and has text. Only SliderBubbleInput has a text field that can change a value and hold a value. |
| [RangeFields](../rhodist-pilot-spark-android/spark-catalog-rangefields.md) | spark-catalog | Jetpack Compose | 56.7 | Both are text fields. Both have a text field that can show a hint. | Only this one has a text field that can work in a form, and has text. Only RangeFields has a text field that can ask for a kind of keyboard, change a value and hold a value. |
| [TextFieldConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-textfieldconfigurationitemview.md) | SparkDemo | SwiftUI | 80.0 | Both are text fields. Both have a text field that can show a hint. | Only this one has a text field that can work in a form, and has text. Only TextFieldConfigurationItemView has a text field that can ask for a kind of keyboard, change a value and hold a value. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-listbox-multiple-elements-home.md) | playground-react | React | 47.2 | Both are text fields. Both have a text field that can show a hint, and have text. | Only this one has a text field that can work in a form. Only Home · playground-react can be read-only and appear elsewhere on the page, and has text that can show content. |
| [NzCronExpressionInput](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcronexpressioninput.md) | ng-zorro-antd | Angular | 67.7 | Both are text fields. Both have a text field that can work in a form. | Only this one has a text field that can show a hint, and has text. Only NzCronExpressionInput has a text field that can react to focus, be disabled and change a value. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-menu-multiple-elements-home.md) | playground-react | React | 52.3 | Both are text fields. Both have a text field that can show a hint, and have text. | Only this one has a text field that can work in a form. Only Home · playground-react has a link that can be disabled and go somewhere. |
