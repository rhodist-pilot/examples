---
name: AlertDialogContent
repository: rhodist-pilot/primitives
source: packages/react/alert-dialog/src/alert-dialog.tsx
framework: React
written or installed: written
owner: none
score: 78.44
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# AlertDialogContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AlertDialogContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["AlertDialogContent"]{1.0000, 1.0000, 0.8333, 0.0714, 0.7000, 0.8572, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeAlertDialog, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 48.0 KB of code from outside its repository, mostly from tslib, react-remove-scroll, react-remove-scroll-bar. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DialogPrimitive.Content"] --> c["AlertDialogContent"]
```

## Similarity

```mermaid
quadrantChart
    title AlertDialogContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AlertDialogContent: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverContent: [0.36, 0.48]
    DialogContent: [0.32, 0.49]
    AlertDialog.Content: [0.32, 0.48]
    AlertDialog: [0.32, 0.58]
    SparkAlertDialog: [0.32, 0.37]
    SelectContent: [0.24, 0.43]
    Calendar: [0.21, 0.34]
    RangeCalendar: [0.21, 0.35]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PopoverContent](radix-ui-react-popover-popovercontent.md) | @radix-ui/react-popover | React | 77.3 | Both can respond to keys, take focus and appear only sometimes, and have a dialog that can show content. | Not found in PopoverContent: what it is for. |
| [DialogContent](radix-ui-react-dialog-dialogcontent.md) | @radix-ui/react-dialog | React | 77.9 | Both can respond to keys, take focus and appear only sometimes, and have a dialog that can show content. | Not found in DialogContent: what it is for. |
| [AlertDialog.Content](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-content.md) | @spark-ui/components | React | 77.4 | Both are alert dialogs. Both can respond to keys, and have an alert dialog that can show content. | Only this one can take focus and appear only sometimes. Only AlertDialog.Content can carry a description, be hidden and carry a label. |
| [AlertDialog](../rhodist-pilot-spark-android/spark-alertdialog.md) | spark | Jetpack Compose | 83.0 | Both are alert dialogs. Both have an alert dialog that can show content. | Only this one can respond to keys and take focus, and has a dialog that can show content. Only AlertDialog has room for content in an alert dialog. |
| [SparkAlertDialog](../rhodist-pilot-spark-android/spark-sparkalertdialog.md) | spark | Jetpack Compose | 70.5 | Both are alert dialogs. Both have an alert dialog that can show content. | Only this one can respond to keys and take focus, and has a dialog that can show content. Only SparkAlertDialog has room for content in an alert dialog. |
| [SelectContent](radix-ui-react-select-selectcontent.md) | @radix-ui/react-select | React | 74.5 | Both can respond to keys, take focus and appear only sometimes, and have room for content. | This one is an alert dialog and SelectContent is a list box. Only SelectContent can appear elsewhere on the page. |
| [Calendar](../rhodist-pilot-bits-ui/bits-ui-calendar.md) | bits-ui | Svelte | 69.0 | Both can respond to keys, appear only sometimes and show content, and have room for content. | Only this one can take focus. Not found in Calendar: what it is for. |
| [RangeCalendar](../rhodist-pilot-bits-ui/bits-ui-rangecalendar.md) | bits-ui | Svelte | 69.5 | Both can respond to keys, appear only sometimes and show content, and have room for content. | Only this one can take focus. Not found in RangeCalendar: what it is for. |
