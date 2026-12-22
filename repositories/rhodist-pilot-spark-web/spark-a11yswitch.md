---
name: A11ySwitch
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Switch.tsx
framework: React
written or installed: written
owner: none
score: 59.71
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

# A11ySwitch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11ySwitch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11ySwitch"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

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
- **Dependency weight.** The component delivers 85.6 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Switch"] --> c["A11ySwitch"]
```

## Similarity

```mermaid
quadrantChart
    title A11ySwitch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11ySwitch: [0.93, 0.50] radius: 8, color: #1a7f37
    SwitchInput: [0.61, 0.91]
    Switch: [0.61, 0.89]
    SwitchRoot: [0.58, 0.88]
    CheckboxBubbleInput: [0.38, 0.61]
    SwitchBubbleInput: [0.38, 0.62]
    FileUploadFilesConfigurationView: [0.31, 0.88]
    CheckboxRoot: [0.31, 0.87]
    A11yTextarea: [0.31, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SwitchInput](spark-ui-components-switchinput.md) | @spark-ui/components | React | 84.3 | Both have a switch that can be read-only, react to focus and be required, and have a checkbox that can react to focus. | This one is a region and SwitchInput is a switch. Only this one has a switch in a region, room for content in a region and text in a region. Only SwitchInput has text. |
| [Switch](spark-ui-components-switch.md) | @spark-ui/components | React | 82.9 | Both have a switch that can be read-only, react to focus and be required, and have a checkbox that can react to focus. | Only this one has a switch in a region, room for content in a region and text in a region. Only Switch has a switch, text and room for content. Not found in Switch: what it is for. |
| [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) | @base-ui/react | React | 82.4 | Both have a switch that can be read-only, react to focus and be required, and have a checkbox that can react to focus. | This one is a region and SwitchRoot is a switch. Only this one has text that can show content, and has a switch in a region and room for content in a region. |
| [CheckboxBubbleInput](../rhodist-pilot-primitives/radix-ui-react-checkbox-checkboxbubbleinput.md) | @radix-ui/react-checkbox | React | 66.2 | Both have a checkbox that can be required, work in a form, be hidden and be disabled. | This one is a region and CheckboxBubbleInput is a checkbox. Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Not found in CheckboxBubbleInput: what it is made of. |
| [SwitchBubbleInput](../rhodist-pilot-primitives/radix-ui-react-switch-switchbubbleinput.md) | @radix-ui/react-switch | React | 67.0 | Both have a checkbox that can be required, work in a form, be hidden and be disabled. | This one is a region and SwitchBubbleInput is a checkbox. Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Not found in SwitchBubbleInput: what it is made of. |
| [FileUploadFilesConfigurationView](../rhodist-pilot-spark-ios/sparkdemo-fileuploadfilesconfigurationview.md) | SparkDemo | SwiftUI | 82.3 | Both are regions. Both can hold a value, have a switch that can change a value and be on or off, and have a switch in a region. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Only FileUploadFilesConfigurationView has a number field that can move in steps, keep a value within limits and change a value. |
| [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) | @base-ui/react | React | 82.0 | Both have a checkbox that can react to focus, be required, work in a form and be hidden. | This one is a region and CheckboxRoot is a checkbox. Only this one has a switch that can be read-only, react to focus and be required. Only CheckboxRoot has a checkbox that can show content, be read-only and carry a label. |
| [A11yTextarea](spark-a11ytextarea.md) | spark | React | 62.4 | Both are regions. Both can be required, be read-only, work in a form and hold a value. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Only A11yTextarea has a text field that can be required, carry a description and be marked invalid. |
