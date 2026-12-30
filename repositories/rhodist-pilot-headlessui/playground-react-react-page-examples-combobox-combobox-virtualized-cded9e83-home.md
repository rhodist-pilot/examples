---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/combobox/combobox-virtualized.tsx
framework: React
written or installed: written
owner: none
score: 44.76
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
rhodist version: source-253f0ffe9790
---

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Home"]{0.6111, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.9500, 0.3708, 0.3896, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 9 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._
- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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
