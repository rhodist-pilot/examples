---
name: Dialog.CloseButton
repository: rhodist-pilot/spark-web
source: packages/components/src/dialog/DialogCloseButton.tsx
framework: React
written or installed: written
owner: none
score: 83.84
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Avatar.Action
  - Button
  - Carousel.NextButton
  - Carousel.PrevButton
  - Combobox.Disclosure
  - Drawer.CloseButton
  - FileUpload.ItemDeleteTrigger
  - Popover.CloseButton
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Dialog.CloseButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dialog.CloseButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Dialog.CloseButton"]{1.0000, 1.0000, 0.9167, 0.6563, 0.7000, 0.1667, 0.9167, 0.8819, 1.0000, 0.5714, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 30.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, aria-label, className, size, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Close"] --> c["Dialog.CloseButton"]
  p1["Icon"] --> c
  p2["IconButton"] --> c
  c --> u0["A11yDialog"]
  c --> u1["ComboboxWithinDialog"]
  c --> u2["DialogForm"]
  c --> u3["DropdownWithinDialog"]
```

**Components built on Dialog.CloseButton**

- [A11yDialog](spark-a11ydialog.md)
- [ComboboxWithinDialog](spark-comboboxwithindialog.md)
- [DialogForm](spark-dialogform.md)
- [DropdownWithinDialog](spark-dropdownwithindialog.md)

## Similarity

```mermaid
quadrantChart
    title Dialog.CloseButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dialog.CloseButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Drawer.CloseButton: [0.86, 0.50]
    Button: [0.85, 0.53]
    Popover.CloseButton: [0.84, 0.39]
    Avatar.Action: [0.84, 0.47]
    Carousel.NextButton: [0.83, 0.43]
    Carousel.PrevButton: [0.83, 0.43]
    Combobox.Disclosure: [0.83, 0.47]
    FileUpload.ItemDeleteTrigger: [0.83, 0.45]
```

The most similar is Drawer.CloseButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) | @spark-ui/components | React | 83.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | — |
| [Button](spark-ui-components-button.md) | @spark-ui/components | React | 85.5 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has text and room for content. |
| [Popover.CloseButton](spark-ui-components-popover-closebutton.md) | @spark-ui/components | React | 77.4 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has room for content. |
| [Avatar.Action](spark-ui-components-avatar-action.md) | @spark-ui/components | React | 82.3 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only Avatar.Action has an icon that can draw a picture. |
| [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md) | @spark-ui/components | React | 79.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has room for content. Only Carousel.NextButton has an icon that can draw a picture. |
| [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) | @spark-ui/components | React | 79.7 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has room for content. Only Carousel.PrevButton has an icon that can draw a picture. |
| [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) | @spark-ui/components | React | 82.2 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has room for content. Only Combobox.Disclosure has an icon that can draw a picture. |
| [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md) | @spark-ui/components | React | 80.8 | Both are buttons. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has room for content. Only FileUpload.ItemDeleteTrigger has an icon that can draw a picture. |
