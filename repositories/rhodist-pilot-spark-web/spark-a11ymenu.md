---
name: A11yMenu
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Menu.tsx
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
rhodist version: source-42e1f44fabbe
---

# A11yMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yMenu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yMenu"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 17 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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
- **Dependency weight.** The component delivers 751.5 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, @floating-ui/core. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
  p0["Button"] --> c["A11yMenu"]
  p1["Menu"] --> c
  p2["Menu.CheckboxItem"] --> c
  p3["Menu.Group"] --> c
  p4["Menu.GroupLabel"] --> c
  p5["Menu.Item"] --> c
  p6["Menu.LinkItem"] --> c
  p7["Menu.Popup"] --> c
  p8["Menu.Portal"] --> c
  p9["Menu.Positioner"] --> c
  p10["6 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yDrawer: [0.53, 0.50]
    A11yAlertDialog: [0.53, 0.50]
    A11yPopover: [0.44, 0.50]
    A11yDialog: [0.43, 0.50]
    A11yPagination: [0.41, 0.55]
    A11yAvatar: [0.41, 0.45]
    A11yIconButton: [0.41, 0.55]
    A11yCollapsible: [0.40, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yDrawer](spark-a11ydrawer.md) | spark | React | 59.7 | Both are regions. Both have text that can control another part and take focus, and have a button that can announce changes and show that it is busy. | Only this one has a menu checkbox that can be on or off and be pressed, and has a menu radio button that can be on or off. Only A11yDrawer can carry a description and carry a label. |
| [A11yAlertDialog](spark-a11yalertdialog.md) | spark | React | 59.7 | Both are regions. Both have text that can control another part and take focus, and have a button that can announce changes and show that it is busy. | Only this one has a menu checkbox that can be on or off and be pressed, and has a menu radio button that can be on or off. Only A11yAlertDialog can carry a description and carry a label. |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a menu checkbox that can be on or off and be pressed, and has a menu radio button that can be on or off. Only A11yPopover can carry a label. |
| [A11yDialog](spark-a11ydialog.md) | spark | React | 59.7 | Both are regions. Both have text that can control another part and take focus, and have a button that can announce changes and show that it is busy. | Only this one has a menu checkbox that can be on or off and be pressed, and has a menu radio button that can be on or off. Only A11yDialog has a text field that can work in a form, be required and carry a description. |
| [A11yPagination](spark-a11ypagination.md) | spark | React | 62.5 | Both are regions. Both have a button that can announce changes, show that it is busy and be disabled, and have a link that can go somewhere. | Only this one has a menu checkbox that can be on or off and be pressed, and has a menu radio button that can be on or off. Only A11yPagination has a link in a button, an icon in a list item and a link in a list item. |
| [A11yAvatar](spark-a11yavatar.md) | spark | React | 56.8 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a menu checkbox that can be on or off and be pressed, and has a menu radio button that can be on or off. Only A11yAvatar has a status that can carry a label, and has an image that can be hidden and load something. |
| [A11yIconButton](spark-a11yiconbutton.md) | spark | React | 62.5 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a menu checkbox that can be on or off and be pressed, and has a menu radio button that can be on or off. |
| [A11yCollapsible](spark-a11ycollapsible.md) | spark | React | 59.7 | Both are regions. Both can control another part, and have a button that can announce changes, show that it is busy and be disabled. | Only this one has a menu checkbox that can be on or off and be pressed, and has a menu radio button that can be on or off. Only A11yCollapsible has a button that can open and close. |
