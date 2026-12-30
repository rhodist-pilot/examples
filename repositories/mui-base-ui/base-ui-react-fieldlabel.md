---
name: FieldLabel
repository: mui/base-ui
source: field/label/FieldLabel.mjs
framework: React
written or installed: installed
author: MUI Team
score: 81.75
findings:
  - component description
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
rhodist version: source-253f0ffe9790
---

# FieldLabel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FieldLabel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["FieldLabel"]{1.0000, 0.8400, 0.4571, 0.8572, 0.9167, 1.0000, 0.2000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 18.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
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
    FormLabel: [0.79, 0.34]
    Label: [0.79, 0.42]
    ResizeButton: [0.63, 0.25]
    ComboboxInternalDismissButton: [0.50, 0.50]
    AlertDialog.Description: [0.44, 0.36]
    AlertDialogDescription: [0.44, 0.36]
    AvatarFallback: [0.44, 0.64]
    CardTexts: [0.44, 0.19]
```

The most similar is FormLabel. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FormLabel](../rhodist-pilot-primitives/radix-ui-react-form-formlabel.md) | @radix-ui/react-form | React | 72.0 | Both are text. Both have text that can be pressed and show content. | — |
| [Label](../rhodist-pilot-primitives/radix-ui-react-label-label.md) | @radix-ui/react-label | React | 76.9 | Both are text. Both have text that can be pressed and show content. | — |
| [ResizeButton](../rhodist-pilot-naive-ui/naive-ui-resizebutton.md) | naive-ui | Vue | 66.9 | Both are text. Both have text that can be pressed. | Only this one has text that can show content. |
| [ComboboxInternalDismissButton](base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both are text. Both have text that can be pressed and show content. | Only ComboboxInternalDismissButton has text that can take focus and carry a label. |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | Only this one has text that can be pressed. |
| [AlertDialogDescription](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are text. Both have text that can show content. | Only this one has text that can be pressed. |
| [AvatarFallback](base-ui-react-avatarfallback.md) | @base-ui/react | React | 90.3 | Both are text. Both have text that can show content. | Only this one has text that can be pressed. |
| [CardTexts](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | Only this one has text that can be pressed. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
