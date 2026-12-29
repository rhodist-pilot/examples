---
name: Switch
repository: rhodist-pilot/acme-design-system
source: src/Switch/Switch.tsx
framework: React
written or installed: written
owner: none
score: 51.23
findings:
  - border tokens
  - color tokens
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few hardcoded values
  - form field name
  - form integration
  - input defaults
  - input documentation
  - keyboard operability
  - labels from page
  - rtl layout awareness
  - spacing tokens
  - state coverage
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - typography tokens
  - usage examples
  - usage guidance
very similar components: none
component version: 2.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Switch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Switch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Switch"]{0.5455, 0.0850, 0.7500, 0.0714, 0.0000, 1.0000, 1.0000, 1.0000, 0.4444, 1.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: checked, onChange, label, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 8 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Right-to-left layout.** The layout has 1 style fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Dependency weight.** The component brings in 0.4 KB of code from outside its repository, mostly from clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Switch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Switch · acme/react: [0.93, 0.50] radius: 8, color: #1a7f37
    ReactSwitch: [0.51, 0.88]
    SvelteSwitch: [0.49, 0.94]
    Switch · rc-component/switch: [0.49, 0.95]
    ConfiguredSwitch: [0.44, 0.77]
    ColorSchemeConfigurationItemView: [0.43, 0.97]
    ToggleConfigurationItemView: [0.43, 0.97]
    Toggle: [0.42, 0.97]
    SparkToggle: [0.40, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ReactSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-reactswitch.md) | @fixture/feature-stated-role | React | 73.9 | Both are switches. Both can show content, and have a switch that can be pressed and be on or off. | Only this one can appear only sometimes, has text that can show content, and has text in a switch. Only ReactSwitch has a switch that can show content and change a value. |
| [SvelteSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-svelteswitch.md) | @fixture/feature-stated-role | Svelte | 77.6 | Both are switches. Both can show content, and have a switch that can be pressed and be on or off. | Only this one can appear only sometimes, has text that can show content, and has text in a switch. Only SvelteSwitch has a switch that can show content and change a value, and has room for content in a switch. |
| [Switch · @rc-component/switch](../react-component-switch/rc-component-switch-switch.md) | @rc-component/switch | React | 78.5 | Both are switches. Both have a switch that can be pressed and be on or off, have text that can show content, and have text in a switch. | Only this one can appear only sometimes, and has text. Only Switch · @rc-component/switch has a switch that can respond to keys, show content and be disabled. |
| [ConfiguredSwitch](../rhodist-pilot-spark-android/spark-catalog-configuredswitch.md) | spark-catalog | Jetpack Compose | 67.4 | Both are switches. Both can appear only sometimes, have a switch that can be on or off, and have text that can show content. | Only this one has a switch that can be pressed, and has text in a switch. Only ConfiguredSwitch has a switch that can be disabled and change a value, and has room for content. |
| [ColorSchemeConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-colorschemeconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are switches. Both can appear only sometimes, and have a switch that can be on or off. | Only this one has a switch that can be pressed, has text that can show content, and has text in a switch. Only ColorSchemeConfigurationItemView has a switch that can change a value. |
| [ToggleConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-toggleconfigurationitemview.md) | SparkDemo | SwiftUI | 79.8 | Both are switches. Both can appear only sometimes, and have a switch that can be on or off. | Only this one has a switch that can be pressed, has text that can show content, and has text in a switch. Only ToggleConfigurationItemView has a switch that can change a value. |
| [Toggle](../rhodist-pilot-known-components/fixture-feature-webcomponents-host-toggle.md) | @fixture/feature-webcomponents-host | Web Components | 95.5 | Both are switches. Both have a switch that can be pressed and be on or off, and have text in a switch. | Only this one can appear only sometimes, and has text that can show content. Only Toggle has a switch that can take focus, respond to keys and carry a label. |
| [SparkToggle](../rhodist-pilot-spark-ios/sparkcomponentselectioncontrols-sparktoggle.md) | SparkComponentSelectionControls | SwiftUI | 80.9 | Both are switches. Both have a switch that can be on or off. | Only this one has a switch that can be pressed, has text that can show content, and has text in a switch. Only SparkToggle has a switch that can change a value. |
