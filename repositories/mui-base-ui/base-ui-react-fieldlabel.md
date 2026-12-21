---
name: FieldLabel
repository: mui/base-ui
source: field/label/FieldLabel.mjs
framework: React
written or installed: installed
author: MUI Team
score: 80.65
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
very similar components:
  - FormLabel
  - Label
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FieldLabel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FieldLabel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["FieldLabel"]{1.0000, 0.8400, 0.4571, 0.8572, 0.9167, 1.0000, 0.2000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 18226 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `FieldLabel.mjs:21`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `FieldLabel.mjs:22`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `FieldLabel.mjs:23`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

## Similarity

```mermaid
quadrantChart
    title FieldLabel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FieldLabel: [0.93, 0.50] radius: 8, color: #1a7f37
    FormLabel: [0.79, 0.36]
    Label: [0.79, 0.42]
    ResizeButton: [0.63, 0.27]
    ComboboxInternalDismissButton: [0.50, 0.52]
    AlertDialog.Description: [0.44, 0.38]
    AlertDialogDescription: [0.44, 0.38]
    AvatarFallback: [0.44, 0.64]
    CardTexts: [0.44, 0.21]
```

The most similar is FormLabel. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FormLabel](../rhodist-pilot-primitives/radix-ui-react-form-formlabel.md) | @radix-ui/react-form | React | 72.0 | Both are text. Both have text that can be pressed and show content. | — |
| [Label](../rhodist-pilot-primitives/radix-ui-react-label-label.md) | @radix-ui/react-label | React | 75.9 | Both are text. Both have text that can be pressed and show content. | — |
| [ResizeButton](../rhodist-pilot-naive-ui/naive-ui-resizebutton.md) | naive-ui | Vue | 66.9 | Both are text. Both have text that can be pressed. | Only this one has text that can show content. |
| [ComboboxInternalDismissButton](base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both are text. Both have text that can be pressed and show content. | Only ComboboxInternalDismissButton has text that can take focus and carry a label. |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | Only this one has text that can be pressed. |
| [AlertDialogDescription](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are text. Both have text that can show content. | Only this one has text that can be pressed. |
| [AvatarFallback](base-ui-react-avatarfallback.md) | @base-ui/react | React | 89.2 | Both are text. Both have text that can show content. | Only this one has text that can be pressed. |
| [CardTexts](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | Only this one has text that can be pressed. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
