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
rhodist version: source-28849daf2d67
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

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 18.8 KB of code from outside its repository, most of it from emulate-tab, @radix-ui/react-slot, class-variance-authority. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Debug leftovers.** Remove the debug artifact. Debug output pollutes the console, risks leaking information, and signals unfinished work. _Effort: small._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    CalendarDay: [0.46, 0.65]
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
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both have a button that can take focus, carry a label, be disabled and show content. | This one is a region and CalendarDay is a button. Only this one has text that can be pressed and show content, and has a button in text. Only CalendarDay has a button that can be pressed, and has room for content. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both have a button that can take focus, carry a label, be disabled and show content. | This one is a region and CalendarNextButton is a button. Only this one has text that can be pressed and show content, and has a button in text. Only CalendarNextButton has a button that can be pressed, and has room for content. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both have a button that can take focus, carry a label, be disabled and show content. | This one is a region and CalendarPrevButton is a button. Only this one has text that can be pressed and show content, and has a button in text. Only CalendarPrevButton has a button that can be pressed, and has room for content. |
| [OneSlidePerMove](spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both have a button that can carry a label, be disabled and show content, and have text that can show content. | Only this one has a button that can take focus, has text that can be pressed, and has a button in text. Only OneSlidePerMove has a region that can show content, and has a button that can announce changes and show that it is busy. |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | spark | React | 64.0 | Both are regions. Both have a button that can carry a label, be disabled and show content, and have text that can show content. | Only this one has a button that can take focus, has text that can be pressed, and has a button in text. Only TwoSlidesPerPage has a region that can show content, and has a button that can announce changes and show that it is busy. |
| [Nudger](../rhodist-pilot-spark-android/spark-nudger.md) | spark | Jetpack Compose | 85.4 | Both can take focus, have a button that can carry a label and be disabled, and have text that can show content. | Only this one has text that can be pressed, has a button that can show content, and has room for content in a button. Only Nudger has a button that can be pressed. Not found in Nudger: what it is for. |
