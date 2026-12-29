---
name: DropdownWithAdjacentButtons
repository: rhodist-pilot/spark-web
source: e2e/components/dropdown-with-adjacent-buttons/index.tsx
framework: React
written or installed: written
owner: none
score: 68.49
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - license compatibility
  - small dependency tree
  - state coverage
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DropdownWithAdjacentButtons

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownWithAdjacentButtons
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["DropdownWithAdjacentButtons"]{1.0000, 1.0000, 0.5000, 0.1000, 0.7692, 0.4286, 0.9167, 0.6486, 0.2222, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 7 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 418.9 KB of code from outside its repository, mostly from downshift, @floating-ui/core, prop-types. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["DropdownWithAdjacentButtons"]
  p1["Dropdown"] --> c
  p2["Dropdown.Item"] --> c
  p3["Dropdown.Items"] --> c
  p4["Dropdown.LeadingIcon"] --> c
  p5["Dropdown.Popover"] --> c
  p6["Dropdown.Trigger"] --> c
  p7["Dropdown.Value"] --> c
  p8["FormField"] --> c
  p9["FormField.Label"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DropdownWithAdjacentButtons
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownWithAdjacentButtons: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownWithinDialog: [0.49, 0.49]
    DropdownMultipleField: [0.48, 0.23]
    DropdownField: [0.48, 0.24]
    A11yPopover: [0.46, 0.35]
    A11yDropdown: [0.44, 0.35]
    Avatar.Action: [0.44, 0.73]
    OneSlidePerMove: [0.44, 0.43]
    TwoSlidesPerPage: [0.44, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropdownWithinDialog](spark-dropdownwithindialog.md) | spark | React | 68.0 | Both have a list item that can be selected and carry a label, have a list that can show content, and have a button that can announce changes. | Only this one has an icon in text. Only DropdownWithinDialog can carry a description, and has text that can control another part and take focus. Not found in either: what it is for. |
| [DropdownMultipleField](spark-dropdownmultiplefield.md) | spark | React | 52.1 | Both have a list item that can be selected, carry a label and show content, and have a list that can show content. | Only this one can be hidden, and has a button that can announce changes and show that it is busy. Only DropdownMultipleField has text in a list. Not found in either: what it is for. |
| [DropdownField](spark-dropdownfield.md) | spark | React | 52.9 | Both have a list item that can be selected, carry a label and show content, and have a list that can show content. | Only this one can be hidden, and has a button that can announce changes and show that it is busy. Not found in either: what it is for. |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a list item that can be selected, and has an icon in a button and room for content in a list item. Only A11yPopover has a button in a region. Not found in this one: what it is for. |
| [A11yDropdown](spark-a11ydropdown.md) | spark | React | 59.7 | Both have a list item that can be selected, carry a label and show content, and have a list that can show content. | Only this one can be hidden, and has a button that can announce changes and show that it is busy. Only A11yDropdown has a list in a region, a button in a region and text in a region. Not found in this one: what it is for. |
| [Avatar.Action](spark-ui-components-avatar-action.md) | @spark-ui/components | React | 82.3 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a list item that can be selected and carry a label, and has an icon in a button. Not found in this one: what it is for. |
| [OneSlidePerMove](spark-oneslidepermove.md) | spark | React | 64.0 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a list item that can be selected and carry a label, and has an icon in a button. Only OneSlidePerMove has an icon in a region, a button in a region and text in a region. Not found in this one: what it is for. |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | spark | React | 64.0 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a list item that can be selected and carry a label, and has an icon in a button. Only TwoSlidesPerPage has an icon in a region, a button in a region and text in a region. Not found in this one: what it is for. |
