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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 7 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
