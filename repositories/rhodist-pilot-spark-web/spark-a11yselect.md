---
name: A11ySelect
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Select.tsx
framework: React
written or installed: written
owner: none
score: 59.66
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - license compatibility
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

# A11ySelect

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11ySelect
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11ySelect"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 16 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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
- **Dependency weight.** The component delivers 10.4 KB of code from outside its repository, most of it from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-primitive. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BookmarkFill"] --> c["A11ySelect"]
  p1["Select"] --> c
  p2["Select.Group"] --> c
  p3["Select.Item"] --> c
  p4["Select.Items"] --> c
  p5["Select.Label"] --> c
  p6["Select.LeadingIcon"] --> c
  p7["Select.Placeholder"] --> c
  p8["Select.Trigger"] --> c
  p9["Select.Value"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11ySelect
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11ySelect: [0.93, 0.50] radius: 8, color: #1a7f37
    Select.Items: [0.43, 0.78]
    SelectBubbleInput: [0.37, 0.70]
    CalendarMonthSelect: [0.29, 0.59]
    CalendarYearSelect: [0.29, 0.59]
    A11yTextarea: [0.29, 0.55]
    A11ySwitch: [0.29, 0.50]
    FileUploadFilesConfigurationView: [0.27, 0.88]
    A11yDropdown: [0.27, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Select.Items](spark-ui-components-select-items.md) | @spark-ui/components | React | 76.4 | Both have a combo box that can work in a form, be required, be disabled and carry a label. | This one is a region and Select.Items is a combo box. Only this one has an option that can hold a value, be disabled and show content. Only Select.Items has room for content in a combo box. |
| [SelectBubbleInput](../rhodist-pilot-primitives/radix-ui-react-select-selectbubbleinput.md) | @radix-ui/react-select | React | 71.4 | Both have a combo box that can work in a form, be required and be disabled, and have an option that can hold a value. | This one is a region and SelectBubbleInput is a combo box. Only this one has a combo box that can carry a label, and has an option that can be disabled and show content. Only SelectBubbleInput has a combo box that can be hidden, take focus and suggest entries. Not found in SelectBubbleInput: what it is made of. |
| [CalendarMonthSelect](../rhodist-pilot-bits-ui/bits-ui-calendarmonthselect.md) | bits-ui | Svelte | 65.0 | Both have an option that can hold a value and show content, and have a combo box that can carry a label and show content. | This one is a region and CalendarMonthSelect is a combo box. Only this one has a combo box that can work in a form, be required and be disabled. Only CalendarMonthSelect has an option that can be selected, and has room for content in a combo box and room for content. |
| [CalendarYearSelect](../rhodist-pilot-bits-ui/bits-ui-calendaryearselect.md) | bits-ui | Svelte | 65.0 | Both have an option that can hold a value and show content, and have a combo box that can carry a label and show content. | This one is a region and CalendarYearSelect is a combo box. Only this one has a combo box that can work in a form, be required and be disabled. Only CalendarYearSelect has an option that can be selected, and has room for content in a combo box and room for content. |
| [A11yTextarea](spark-a11ytextarea.md) | spark | React | 62.4 | Both are regions. Both can be required, work in a form, hold a value and change a value. | Only this one has a combo box that can work in a form and be required, and has an option that can hold a value. Only A11yTextarea has a text field that can work in a form, be required and carry a description. |
| [A11ySwitch](spark-a11yswitch.md) | spark | React | 59.7 | Both are regions. Both can be required, work in a form, hold a value and change a value. | Only this one has a combo box that can be required, carry a label and show content. Only A11ySwitch has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. |
| [FileUploadFilesConfigurationView](../rhodist-pilot-spark-ios/sparkdemo-fileuploadfilesconfigurationview.md) | SparkDemo | SwiftUI | 82.3 | Both are regions. Both have a combo box that can change a value and hold a value, and have a combo box in a region and text in a region. | Only this one has a combo box that can work in a form and be required, and has an option that can hold a value. Only FileUploadFilesConfigurationView has a number field that can move in steps, keep a value within limits and change a value. |
| [A11yDropdown](spark-a11ydropdown.md) | spark | React | 59.7 | Both are regions. Both can be disabled and carry a label, have text that can show content, and have room for content in a region. | Only this one has a combo box that can work in a form and be required, and has an option that can hold a value. Only A11yDropdown has a list item that can be selected and carry a label, and has a list that can show content. |
