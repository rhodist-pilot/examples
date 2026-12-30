---
name: ColorPicker
repository: rhodist-pilot/naive-ui
source: src/color-picker/src/ColorPicker.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 57.8
findings:
  - boolean input hygiene
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - style overrides
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ColorPicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ColorPicker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ColorPicker"]{1.0000, 0.4758, 0.2143, 0.0000, 0.5000, 0.6108, 1.0000, 0.6818, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, show, defaultShow, defaultValue, modes, placement, to, showAlpha, showPreview, swatches, disabled, actions, internalActions, size, renderLabel, onComplete, onConfirm, onClear, onUpdate:show, onUpdateShow, onUpdate:value, onUpdateValue. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Input count.** The component takes 22 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: value, show, defaultValue, modes, placement, to, swatches, disabled, actions, internalActions, size, renderLabel, onComplete, onConfirm, onClear, onUpdate:show, onUpdateShow, onUpdate:value, onUpdateValue. Add a type to each one. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showAlpha / showPreview. Combine them into a single input that lists the options. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 232.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 33.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 210.4 KB of code from outside its repository, mostly from lodash-es, vueuc, @juggle/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 87 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 801 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ColorPickerTrigger"] --> c["ColorPicker"]
  p1["VBinder"] --> c
  p2["VFollower"] --> c
  p3["VTarget"] --> c
  c --> u0["ThemeEditor"]
```

**Components built on ColorPicker**

- [ThemeEditor](naive-ui-themeeditor.md)

## Similarity

```mermaid
quadrantChart
    title ColorPicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ColorPicker: [0.93, 0.50] radius: 8, color: #1a7f37
    ToastAction: [0.25, 0.59]
    ChipView: [0.24, 0.74]
    SparkCard: [0.24, 0.89]
    ColorSelector: [0.23, 0.54]
    SparkAwarenessCard: [0.21, 0.89]
    AlertDialogPortal: [0.21, 0.72]
    CursorHandle: [0.21, 0.78]
    DialogPortal: [0.21, 0.72]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToastAction](../rhodist-pilot-primitives/radix-ui-react-toast-toastaction.md) | @radix-ui/react-toast | React | 63.2 | Both can appear elsewhere on the page, be pressed, appear only sometimes and show content. | Only this one can hold a value. Not found in either: what it is for. |
| [ChipView](../rhodist-pilot-spark-ios/sparkcomponentchip-chipview.md) | SparkComponentChip | SwiftUI | 72.3 | Both can appear elsewhere on the page, be pressed and appear only sometimes. | Only this one can hold a value and show content. Not found in this one: what it is for. |
| [SparkCard](../rhodist-pilot-spark-ios/sparkcomponentcard-sparkcard.md) | SparkComponentCard | SwiftUI | 81.2 | Both can appear elsewhere on the page, be pressed and appear only sometimes. | Only this one can hold a value and show content. Not found in either: what it is for. |
| [ColorSelector](../rhodist-pilot-spark-android/spark-catalog-colorselector.md) | spark-catalog | Jetpack Compose | 60.3 | Both can appear elsewhere on the page, be pressed, appear only sometimes and show content. | Only this one can hold a value. Not found in this one: what it is for. |
| [SparkAwarenessCard](../rhodist-pilot-spark-ios/sparkcomponentcard-sparkawarenesscard.md) | SparkComponentCard | SwiftUI | 81.2 | Both can appear elsewhere on the page, be pressed and appear only sometimes. | Only this one can hold a value and show content. Only SparkAwarenessCard can be hidden. Not found in either: what it is for. |
| [AlertDialogPortal](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogportal.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can hold a value and be pressed. Not found in this one: what it is for. Not found in AlertDialogPortal: what it is for and what it is made of. |
| [CursorHandle](../compose-foundation/foundation-cursorhandle.md) | foundation | Jetpack Compose | 74.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can hold a value and be pressed. Not found in this one: what it is for. Not found in CursorHandle: what it is for and what it is made of. |
| [DialogPortal](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogportal.md) | @radix-ui/react-dialog | React | 71.0 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can hold a value and be pressed. Not found in this one: what it is for. Not found in DialogPortal: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
