---
name: A11yChip
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Chip.tsx
framework: React
written or installed: written
owner: none
score: 52.92
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - license compatibility
  - no debug output
  - small dependency tree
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

# A11yChip

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yChip
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["A11yChip"]{1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.7500, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 18.8 KB of code from outside its repository, mostly from emulate-tab, @radix-ui/react-slot, class-variance-authority. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Code Quality

- **Debug leftovers.** The component contains 1 debugging statement left over from development. Remove it. _Effort: small._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Chip"] --> c["A11yChip"]
  p1["Chip.ClearButton"] --> c
  p2["Chip.Content"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yChip
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yChip: [0.93, 0.50] radius: 8, color: #1a7f37
    Chip.ClearButton: [0.60, 0.97]
    BaseInput: [0.47, 0.89]
    CalendarDay: [0.46, 0.70]
    CalendarNextButton: [0.46, 0.73]
    CalendarPrevButton: [0.46, 0.73]
    OneSlidePerMove: [0.42, 0.69]
    TwoSlidesPerPage: [0.42, 0.69]
    Nudger: [0.41, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Chip.ClearButton](spark-ui-components-chip-clearbutton.md) | @spark-ui/components | React | 82.8 | Both have a button that can take focus, carry a label and be disabled, and have text that can be pressed. | This one is a region and Chip.ClearButton is a button. Only this one has text that can show content, and has text in a region and room for content in text. Only Chip.ClearButton has text. |
| [BaseInput](../react-component-input/rc-component-input-baseinput.md) | @rc-component/input | React | 76.1 | Both have a button that can take focus, carry a label and show content, and have text that can show content. | Only this one has text that can be pressed, and has a button that can be disabled. Only BaseInput has a button that can be pressed. Not found in BaseInput: what it is for. |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 64.8 | Both have a button that can take focus, carry a label, be disabled and show content. | This one is a region and CalendarDay is a button. Only this one has text that can be pressed and show content, and has a button in text. Only CalendarDay has a button that can be pressed, and has room for content. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both have a button that can take focus, carry a label, be disabled and show content. | This one is a region and CalendarNextButton is a button. Only this one has text that can be pressed and show content, and has a button in text. Only CalendarNextButton has a button that can be pressed, and has room for content. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both have a button that can take focus, carry a label, be disabled and show content. | This one is a region and CalendarPrevButton is a button. Only this one has text that can be pressed and show content, and has a button in text. Only CalendarPrevButton has a button that can be pressed, and has room for content. |
| [OneSlidePerMove](spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both have a button that can carry a label, be disabled and show content, and have text that can show content. | Only this one has a button that can take focus, has text that can be pressed, and has a button in text. Only OneSlidePerMove has a region that can show content, and has a button that can announce changes and show that it is busy. |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | spark | React | 64.0 | Both are regions. Both have a button that can carry a label, be disabled and show content, and have text that can show content. | Only this one has a button that can take focus, has text that can be pressed, and has a button in text. Only TwoSlidesPerPage has a region that can show content, and has a button that can announce changes and show that it is busy. |
| [Nudger](../rhodist-pilot-spark-android/spark-nudger.md) | spark | Jetpack Compose | 85.4 | Both can take focus, have a button that can carry a label and be disabled, and have text that can show content. | Only this one has text that can be pressed, has a button that can show content, and has room for content in a button. Only Nudger has a button that can be pressed. Not found in Nudger: what it is for. |
