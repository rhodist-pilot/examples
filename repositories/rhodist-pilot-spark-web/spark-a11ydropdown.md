---
name: A11yDropdown
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Dropdown.tsx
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
rhodist version: source-253f0ffe9790
---

# A11yDropdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yDropdown
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yDropdown"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 12 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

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
- **Dependency weight.** The component brings in 418.9 KB of code from outside its repository, mostly from downshift, @floating-ui/core, prop-types. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BookmarkFill"] --> c["A11yDropdown"]
  p1["Dropdown"] --> c
  p2["Dropdown.Item"] --> c
  p3["Dropdown.Items"] --> c
  p4["Dropdown.LeadingIcon"] --> c
  p5["Dropdown.Popover"] --> c
  p6["Dropdown.Trigger"] --> c
  p7["Dropdown.Value"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yDropdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yDropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownMultipleField: [0.61, 0.37]
    DropdownField: [0.60, 0.39]
    DropdownWithAdjacentButtons: [0.44, 0.65]
    A11yProgressTracker: [0.43, 0.50]
    A11yCombobox: [0.41, 0.50]
    A11yPopover: [0.40, 0.50]
    OneSlidePerMove: [0.38, 0.57]
    TwoSlidesPerPage: [0.38, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropdownMultipleField](spark-dropdownmultiplefield.md) | spark | React | 52.1 | Both have a list item that can be selected, carry a label and show content, and have a list that can show content. | Only this one has a list in a region, a button in a region and text in a region. Only DropdownMultipleField has text in a list, a list and a button. Not found in DropdownMultipleField: what it is for. |
| [DropdownField](spark-dropdownfield.md) | spark | React | 52.9 | Both have a list item that can be selected, carry a label and show content, and have a list that can show content. | Only this one has a list in a region, a button in a region and text in a region. Only DropdownField has a list, a button and text. Not found in DropdownField: what it is for. |
| [DropdownWithAdjacentButtons](spark-dropdownwithadjacentbuttons.md) | spark | React | 68.5 | Both have a list item that can be selected, carry a label and show content, and have a list that can show content. | Only this one has a list in a region, a button in a region and text in a region. Only DropdownWithAdjacentButtons can be hidden, and has a button that can announce changes and show that it is busy. Not found in DropdownWithAdjacentButtons: what it is for. |
| [A11yProgressTracker](spark-a11yprogresstracker.md) | spark | React | 59.7 | Both are regions. Both have a list that can show content, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a list item that can be selected, carry a label and show content. Only A11yProgressTracker has a list item that can mark the current item, has text that can be hidden, and has a list in a navigation. |
| [A11yCombobox](spark-a11ycombobox.md) | spark | React | 59.7 | Both are regions. Both have a list item that can be selected, carry a label and show content, and have a list that can show content. | Only A11yCombobox has a list that can show that it is busy, has a text field that can be pressed, and has a button that can be hidden. |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both can carry a label, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a list item that can be selected, and has an icon in a button and room for content in a list item. Only A11yPopover can be hidden, and has a button that can announce changes and show that it is busy. |
| [OneSlidePerMove](spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both can carry a label, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a list item that can be selected and carry a label, and has a list in a region. Only OneSlidePerMove can be hidden, and has a button that can announce changes and show that it is busy. |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | spark | React | 64.0 | Both are regions. Both can carry a label, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a list item that can be selected and carry a label, and has a list in a region. Only TwoSlidesPerPage can be hidden, and has a button that can announce changes and show that it is busy. |
