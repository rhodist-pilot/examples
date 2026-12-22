---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/combobox/combobox-virtualized.tsx
framework: React
written or installed: written
owner: none
score: 44.7
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - focus management
  - form integration
  - keyboard operability
  - labels from page
  - no known vulnerabilities
  - pluralization
  - simple functions
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Home"]{0.6111, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.9500, 0.3708, 0.3736, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 123 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 9 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._
- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._
- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Combobox"] --> c["Home"]
  p1["Combobox.Button"] --> c
  p2["Combobox.Input"] --> c
  p3["Combobox.Label"] --> c
  p4["Combobox.Option"] --> c
  p5["Combobox.Options"] --> c
  p6["Example"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home: [0.93, 0.50] radius: 8, color: #1a7f37
    OptionalEnumConfigurationItemView: [0.41, 0.97]
    OptionalPickerConfigurationItemView: [0.41, 0.96]
    SelectBubbleInput: [0.40, 0.94]
    ColorTokensConfigurationItemView: [0.40, 0.97]
    EnumConfigurationItemView: [0.40, 0.97]
    PickerConfigurationItemView: [0.40, 0.92]
    ThemeConfigurationItemView: [0.40, 0.97]
    CalendarMonthSelect: [0.40, 0.84]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [OptionalEnumConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-optionalenumconfigurationitemview.md) | SparkDemo | SwiftUI | 75.0 | Both are combo boxes. Both can appear only sometimes, and have a combo box that can change a value and hold a value. | Only this one can be read-only and appear elsewhere on the page, and has an option that can hold a value. Only OptionalEnumConfigurationItemView has text in a combo box, a list in a combo box and a combo box. |
| [OptionalPickerConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-optionalpickerconfigurationitemview.md) | SparkDemo | SwiftUI | 72.5 | Both are combo boxes. Both can appear only sometimes, and have a combo box that can change a value and hold a value. | Only this one can be read-only and appear elsewhere on the page, and has an option that can hold a value. Only OptionalPickerConfigurationItemView has text in a combo box, a list in a combo box and a combo box. |
| [SelectBubbleInput](../rhodist-pilot-primitives/radix-ui-react-select-selectbubbleinput.md) | @radix-ui/react-select | React | 71.4 | Both are combo boxes. Both can appear elsewhere on the page, have an option that can hold a value, and have a combo box that can change a value and hold a value. | Only this one can be read-only, has text that can show content, and has an icon that can draw a picture. Only SelectBubbleInput has a combo box that can work in a form, be required and take focus. Not found in SelectBubbleInput: what it is made of. |
| [ColorTokensConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-colortokensconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are combo boxes. Both can appear only sometimes, and have a combo box that can change a value and hold a value. | Only this one can be read-only and appear elsewhere on the page, and has an option that can hold a value. Only ColorTokensConfigurationItemView has a list in a combo box and a combo box. |
| [EnumConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-enumconfigurationitemview.md) | SparkDemo | SwiftUI | 77.4 | Both are combo boxes. Both can appear only sometimes, and have a combo box that can change a value and hold a value. | Only this one can be read-only and appear elsewhere on the page, and has an option that can hold a value. Only EnumConfigurationItemView has a list in a combo box and a combo box. |
| [PickerConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-pickerconfigurationitemview.md) | SparkDemo | SwiftUI | 70.0 | Both are combo boxes. Both can appear only sometimes, and have a combo box that can change a value and hold a value. | Only this one can be read-only and appear elsewhere on the page, and has an option that can hold a value. Only PickerConfigurationItemView has a list in a combo box and a combo box. |
| [ThemeConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-themeconfigurationitemview.md) | SparkDemo | SwiftUI | 77.4 | Both are combo boxes. Both can appear only sometimes, and have a combo box that can change a value and hold a value. | Only this one can be read-only and appear elsewhere on the page, and has an option that can hold a value. Only ThemeConfigurationItemView has a list in a combo box and a combo box. |
| [CalendarMonthSelect](../rhodist-pilot-bits-ui/bits-ui-calendarmonthselect.md) | bits-ui | Svelte | 65.0 | Both are combo boxes. Both have an option that can hold a value, have a combo box that can change a value and hold a value, and have an option in a combo box. | Only this one can be read-only and appear elsewhere on the page, and has text that can show content. Only CalendarMonthSelect has a combo box that can carry a label and show content, and has an option that can be selected. |
