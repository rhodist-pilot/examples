---
name: DialogContent
repository: rhodist-pilot/primitives
source: packages/react/dialog/src/dialog.tsx
framework: React
written or installed: written
owner: none
score: 77.93
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - few todos
  - focus management
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.3.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DialogContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DialogContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["DialogContent"]{0.9048, 1.0000, 0.8333, 0.2857, 0.8000, 0.5000, 0.8414, 1.0000, 1.0000, 0.2500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeDialog. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 511 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DialogContentImpl"] --> c["DialogContent"]
  p1["DialogContentModal"] --> c
  p2["DialogContentNonModal"] --> c
  p3["DismissableLayer"] --> c
  p4["FocusScope"] --> c
  p5["FocusScopeBranchProvider"] --> c
  p6["Presence"] --> c
  c --> u0["AlertDialogContent"]
```

**Components built on DialogContent**

- [AlertDialogContent](radix-ui-react-alert-dialog-alertdialogcontent.md)

## Similarity

```mermaid
quadrantChart
    title DialogContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DialogContent: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogContent: [0.32, 0.51]
    PopoverContent: [0.32, 0.49]
    Command: [0.23, 0.42]
    SliderThumb: [0.23, 0.31]
    SelectContent: [0.20, 0.44]
    FocusScope: [0.20, 0.43]
    BottomSheet: [0.19, 0.56]
    ConfiguredBottomSheet: [0.19, 0.05]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogContent](radix-ui-react-alert-dialog-alertdialogcontent.md) | @radix-ui/react-alert-dialog | React | 78.4 | Both can respond to keys, take focus and appear only sometimes, and have a dialog that can show content. | Not found in this one: what it is for. |
| [PopoverContent](radix-ui-react-popover-popovercontent.md) | @radix-ui/react-popover | React | 77.3 | Both can respond to keys, take focus and appear only sometimes, and have a dialog that can show content. | Not found in either: what it is for. |
| [Command](../rhodist-pilot-bits-ui/bits-ui-command.md) | bits-ui | Svelte | 73.1 | Both can respond to keys, take focus, appear only sometimes and show content. | Only this one has a dialog that can show content. Only Command has room for content in an application, text in an application and room for content in text. Not found in this one: what it is for. |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can respond to keys, take focus, appear only sometimes and show content. | Only this one has a dialog that can show content. Only SliderThumb has room for content in text. Not found in either: what it is for. |
| [SelectContent](radix-ui-react-select-selectcontent.md) | @radix-ui/react-select | React | 74.5 | Both can respond to keys, take focus, appear only sometimes and show content. | Only SelectContent can appear elsewhere on the page. Not found in this one: what it is for. |
| [FocusScope](radix-ui-react-focus-scope-focusscope.md) | @radix-ui/react-focus-scope | React | 73.7 | Both can respond to keys, take focus and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [BottomSheet](../rhodist-pilot-spark-android/spark-bottomsheet.md) | spark | Jetpack Compose | 81.3 | Both can appear only sometimes, and have a dialog that can show content. | Only this one can respond to keys and take focus. Only BottomSheet can appear elsewhere on the page, and has room for content in a dialog. Not found in this one: what it is for. |
| [ConfiguredBottomSheet](../rhodist-pilot-spark-android/spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-configuredbottomsheet.md) | spark-catalog | Jetpack Compose | 51.1 | Both can appear only sometimes, and have a dialog that can show content. | Only this one can respond to keys and take focus. Only ConfiguredBottomSheet can appear elsewhere on the page, and has room for content in a dialog. Not found in this one: what it is for. |
