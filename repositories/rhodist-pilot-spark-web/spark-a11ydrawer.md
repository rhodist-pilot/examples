---
name: A11yDrawer
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Drawer.tsx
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
very similar components:
  - A11yAlertDialog
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# A11yDrawer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yDrawer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yDrawer"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 7 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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
- **Dependency weight.** The component delivers 324.4 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, use-sync-external-store. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
  p0["Button"] --> c["A11yDrawer"]
  p1["Drawer"] --> c
  p2["Drawer.Body"] --> c
  p3["Drawer.CloseButton"] --> c
  p4["Drawer.Content"] --> c
  p5["Drawer.Description"] --> c
  p6["Drawer.Footer"] --> c
  p7["Drawer.Header"] --> c
  p8["Drawer.Overlay"] --> c
  p9["Drawer.Portal"] --> c
  p10["2 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yDrawer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yDrawer: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yAlertDialog: [0.81, 0.50]
    A11yPopover: [0.61, 0.50]
    A11yDialog: [0.60, 0.50]
    OneSlidePerMove: [0.57, 0.57]
    TwoSlidesPerPage: [0.57, 0.57]
    A11yIconButton: [0.54, 0.55]
    A11yAvatar: [0.54, 0.45]
    A11yMenu: [0.53, 0.50]
```

The most similar is A11yAlertDialog. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yAlertDialog](spark-a11yalertdialog.md) | spark | React | 59.7 | Both are regions. Both have text that can control another part, have a region that can show content, and have a button that can announce changes and show that it is busy. | — |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both have a region that can show content, and have a button that can announce changes, show that it is busy and be disabled. | Only this one can carry a description, and has text that can control another part and take focus. |
| [A11yDialog](spark-a11ydialog.md) | spark | React | 59.7 | Both are regions. Both have text that can control another part, have a dialog that can show content, have a region that can show content, and have a button that can announce changes. | Only A11yDialog has a text field that can work in a form, be required and be marked invalid. |
| [OneSlidePerMove](spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both have a region that can show content, and have a button that can announce changes, show that it is busy and be disabled. | Only this one can carry a description, and has text that can control another part and take focus. Only OneSlidePerMove has an icon that can draw a picture. |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | spark | React | 64.0 | Both are regions. Both have a region that can show content, and have a button that can announce changes, show that it is busy and be disabled. | Only this one can carry a description, and has text that can control another part and take focus. Only TwoSlidesPerPage has an icon that can draw a picture. |
| [A11yIconButton](spark-a11yiconbutton.md) | spark | React | 62.5 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one can carry a description, and has text that can control another part and take focus. Only A11yIconButton has an icon that can draw a picture. |
| [A11yAvatar](spark-a11yavatar.md) | spark | React | 56.8 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one can carry a description, and has text that can control another part and take focus. Only A11yAvatar has an image that can load something and show an image or media, and has an icon that can draw a picture. |
| [A11yMenu](spark-a11ymenu.md) | spark | React | 59.7 | Both are regions. Both have text that can control another part and take focus, and have a button that can announce changes and show that it is busy. | Only this one can carry a description and carry a label. Only A11yMenu has a menu checkbox that can be on or off and be pressed, and has a menu radio button that can be on or off. |
