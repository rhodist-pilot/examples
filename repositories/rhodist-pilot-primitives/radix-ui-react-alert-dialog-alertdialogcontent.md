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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeAlertDialog, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 48.0 KB of code from outside its repository, most of it from tslib, react-remove-scroll, react-remove-scroll-bar. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
