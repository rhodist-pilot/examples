---
name: DropdownWithinDialog
repository: rhodist-pilot/spark-web
source: e2e/components/dropdown-within-dialog/index.tsx
framework: React
written or installed: written
owner: none
score: 67.96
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

# DropdownWithinDialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownWithinDialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["DropdownWithinDialog"]{1.0000, 1.0000, 0.5000, 0.1000, 0.7692, 0.4286, 0.9167, 0.6486, 0.1000, 0.3750, 1.0000}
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

- **Translatable text.** Wrap the 9 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 729.0 KB of code from outside its repository, most of it from @base-ui/react, downshift, @base-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["DropdownWithinDialog"]
  p1["Dialog"] --> c
  p2["Dialog.Body"] --> c
  p3["Dialog.CloseButton"] --> c
  p4["Dialog.Content"] --> c
  p5["Dialog.Header"] --> c
  p6["Dialog.Overlay"] --> c
  p7["Dialog.Portal"] --> c
  p8["Dialog.Title"] --> c
  p9["Dialog.Trigger"] --> c
  p10["8 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DropdownWithinDialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownWithinDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yDrawer: [0.53, 0.36]
    A11yAlertDialog: [0.52, 0.36]
    DropdownWithAdjacentButtons: [0.49, 0.51]
    DialogForm: [0.48, 0.49]
    DrawerForm: [0.48, 0.49]
    ComboboxWithinDialog: [0.47, 0.50]
    A11yDialog: [0.37, 0.36]
    DropdownField: [0.36, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yDrawer](spark-a11ydrawer.md) | spark | React | 59.7 | Both have text that can control another part, have a dialog that can show content, have a region that can show content, and have a button that can announce changes. | Only this one has a list item that can be selected, and has an icon in a button and room for content in a list item. Only A11yDrawer has a button in a region and text in a region. Not found in this one: what it is for. |
| [A11yAlertDialog](spark-a11yalertdialog.md) | spark | React | 59.7 | Both have text that can control another part, have a region that can show content, and have a button that can announce changes and show that it is busy. | Only this one has a list item that can be selected, and has an icon in a button and room for content in a list item. Only A11yAlertDialog has a button in a region and text in a region. Not found in this one: what it is for. |
| [DropdownWithAdjacentButtons](spark-dropdownwithadjacentbuttons.md) | spark | React | 68.5 | Both have a list item that can be selected and carry a label, have a list that can show content, and have a button that can announce changes. | Only this one can carry a description, and has text that can control another part and take focus. Only DropdownWithAdjacentButtons has an icon in text. Not found in either: what it is for. |
| [DialogForm](spark-dialogform.md) | spark | React | 67.5 | Both have a list item that can be selected and carry a label, have text that can control another part, and have a dialog that can show content. | Only DialogForm has a text field that can work in a form, be required and be marked invalid. Not found in either: what it is for. |
| [DrawerForm](spark-drawerform.md) | spark | React | 67.5 | Both have a list item that can be selected and carry a label, have text that can control another part, and have a dialog that can show content. | Only DrawerForm has a text field that can work in a form, be required and be marked invalid. Not found in either: what it is for. |
| [ComboboxWithinDialog](spark-comboboxwithindialog.md) | spark | React | 67.9 | Both have a list item that can be selected and carry a label, have text that can control another part, and have a dialog that can show content. | Only ComboboxWithinDialog has a list that can show that it is busy, and has a text field that can be pressed and be marked invalid. Not found in either: what it is for. |
| [A11yDialog](spark-a11ydialog.md) | spark | React | 59.7 | Both have text that can control another part, have a dialog that can show content, have a region that can show content, and have a button that can announce changes. | Only this one has a list item that can be selected, and has an icon in a button and room for content in a list item. Only A11yDialog has a text field that can work in a form, be required and be marked invalid. Not found in this one: what it is for. |
| [DropdownField](spark-dropdownfield.md) | spark | React | 52.9 | Both have a list item that can be selected, carry a label and show content, and have a list that can show content. | Only this one has text that can control another part, and has a button that can announce changes and show that it is busy. Not found in either: what it is for. |
