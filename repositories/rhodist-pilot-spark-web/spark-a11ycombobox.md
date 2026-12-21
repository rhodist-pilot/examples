---
name: A11yCombobox
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Combobox.tsx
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
rhodist version: source-42e1f44fabbe
---

# A11yCombobox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yCombobox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yCombobox"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 14 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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
  p0["Combobox"] --> c["A11yCombobox"]
  p1["Combobox.ClearButton"] --> c
  p2["Combobox.Disclosure"] --> c
  p3["Combobox.Empty"] --> c
  p4["Combobox.Input"] --> c
  p5["Combobox.Item"] --> c
  p6["Combobox.Items"] --> c
  p7["Combobox.LeadingIcon"] --> c
  p8["Combobox.Popover"] --> c
  p9["Combobox.SelectedItems"] --> c
  p10["2 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yCombobox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yCombobox: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxWithinDialog: [0.62, 0.64]
    A11yInput: [0.56, 0.50]
    A11yDialog: [0.53, 0.50]
    DialogForm: [0.45, 0.63]
    DrawerForm: [0.45, 0.63]
    A11yDrawer: [0.42, 0.50]
    A11yDropdown: [0.41, 0.50]
    A11yAlertDialog: [0.41, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxWithinDialog](spark-comboboxwithindialog.md) | spark | React | 67.9 | Both have a list that can show that it is busy, have a text field that can be pressed, and have a list item that can be selected and carry a label. | Only this one has a list in a region. Only ComboboxWithinDialog has text that can control another part, take focus and be hidden. Not found in ComboboxWithinDialog: what it is for. |
| [A11yInput](spark-a11yinput.md) | spark | React | 59.7 | Both are regions. Both have a text field that can carry a description, be marked invalid and respond to keys, and have a button that can announce changes. | Only this one has a list that can show that it is busy, has a text field that can be pressed, and has a list item that can be selected. Only A11yInput has a text field that can work in a form and be required. |
| [A11yDialog](spark-a11ydialog.md) | spark | React | 59.7 | Both are regions. Both have a text field that can carry a description, be marked invalid and respond to keys, and have a button that can announce changes. | Only this one has a list that can show that it is busy, has a text field that can be pressed, and has a list item that can be selected. Only A11yDialog has a text field that can work in a form and be required, and has text that can control another part. |
| [DialogForm](spark-dialogform.md) | spark | React | 67.5 | Both have a list item that can be selected and carry a label, and have a text field that can carry a description and be marked invalid. | Only this one has a list that can show that it is busy, and has a text field that can be pressed and react to focus. Only DialogForm has a text field that can work in a form and be required, and has text that can control another part. Not found in DialogForm: what it is for. |
| [DrawerForm](spark-drawerform.md) | spark | React | 67.5 | Both have a list item that can be selected and carry a label, and have a text field that can carry a description and be marked invalid. | Only this one has a list that can show that it is busy, and has a text field that can be pressed and react to focus. Only DrawerForm has a text field that can work in a form and be required, and has text that can control another part. Not found in DrawerForm: what it is for. |
| [A11yDrawer](spark-a11ydrawer.md) | spark | React | 59.7 | Both are regions. Both can carry a description, and have a button that can announce changes, show that it is busy and be disabled. | Only this one has a list that can show that it is busy, has a text field that can be pressed, and has a list item that can be selected. Only A11yDrawer has text that can control another part, take focus and be hidden. |
| [A11yDropdown](spark-a11ydropdown.md) | spark | React | 59.7 | Both are regions. Both have a list item that can be selected, carry a label and show content, and have a list that can show content. | Only this one has a list that can show that it is busy, has a text field that can be pressed, and has a button that can be hidden. |
| [A11yAlertDialog](spark-a11yalertdialog.md) | spark | React | 59.7 | Both are regions. Both can carry a description, and have a button that can announce changes, show that it is busy and be disabled. | Only this one has a list that can show that it is busy, has a text field that can be pressed, and has a list item that can be selected. Only A11yAlertDialog has text that can control another part, take focus and be hidden. |
