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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 6 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 6.8 KB of code from outside its repository, most of it from phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
