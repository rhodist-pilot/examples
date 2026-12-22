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
rhodist version: source-28849daf2d67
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

- **Translatable text.** Wrap the 12 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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
- **Dependency weight.** The component delivers 418.9 KB of code from outside its repository, most of it from downshift, @floating-ui/core, prop-types. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
