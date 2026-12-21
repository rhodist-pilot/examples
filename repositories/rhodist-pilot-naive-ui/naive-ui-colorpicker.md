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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, show, defaultShow, defaultValue, modes, placement, to, showAlpha, showPreview, swatches, disabled, actions, internalActions, size, renderLabel, onComplete, onConfirm, onClear, onUpdate:show, onUpdateShow, onUpdate:value, onUpdateValue. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Input count.** The component takes 22 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: value, show, defaultValue, modes, placement, to, swatches, disabled, actions, internalActions, size, renderLabel, onComplete, onConfirm, onClear, onUpdate:show, onUpdateShow, onUpdate:value, onUpdateValue. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showAlpha / showPreview. _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 232614 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 33382 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 210.4 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 87. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 801 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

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
