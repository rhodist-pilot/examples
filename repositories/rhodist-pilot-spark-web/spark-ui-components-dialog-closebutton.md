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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 30618 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, aria-label, className, size, children. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
