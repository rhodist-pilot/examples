---
name: Dialog
repository: rhodist-pilot/primitives
source: packages/react/dialog/src/dialog.tsx
framework: React
written or installed: written
owner: none
score: 73.15
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - few todos
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small files
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.3.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Dialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dialog
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Dialog"]{1.0000, 0.7813, 0.0714, 0.8000, 0.5000, 0.8414, 1.0000, 1.0000, 0.5000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, open, defaultOpen, onOpenChange, modal, \_\_scopeDialog. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 511 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["Dialog"] --> u0["AlertDialog"]
```

**Components built on Dialog**

- [AlertDialog](radix-ui-react-alert-dialog-alertdialog.md)

## Similarity

```mermaid
quadrantChart
    title Dialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dialog: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.14, 0.49]
    Affix: [0.14, 0.38]
    Ai: [0.14, 0.73]
    AlertDescription: [0.14, 0.20]
    AlertDialog: [0.14, 0.46]
    AlertDialog.Body: [0.14, 0.59]
    AlertDialogProvider: [0.14, 0.68]
    AnimatedButtons: [0.14, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Ai](../rhodist-pilot-spark-android/spark-ai.md) | spark | Jetpack Compose | 87.0 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDescription](../rhodist-pilot-bits-ui/docs-alertdescription.md) | docs | Svelte | 55.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog](radix-ui-react-alert-dialog-alertdialog.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Body](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-body.md) | @spark-ui/components | React | 78.6 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogProvider](../rhodist-pilot-spark-web/spark-ui-components-alertdialogprovider.md) | @spark-ui/components | React | 83.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedButtons](../rhodist-pilot-spark-web/spark-animatedbuttons.md) | spark | React | 62.4 | Both can show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
