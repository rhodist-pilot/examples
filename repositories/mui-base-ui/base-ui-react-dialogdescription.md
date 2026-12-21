---
name: DialogDescription
repository: mui/base-ui
source: dialog/description/DialogDescription.mjs
framework: React
written or installed: installed
author: MUI Team
score: 79.15
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DialogDescription

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DialogDescription
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["DialogDescription"]{1.0000, 0.8000, 0.4286, 0.8572, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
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

#### Code Quality

- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `DialogDescription.mjs:15`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `DialogDescription.mjs:16`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `DialogDescription.mjs:17`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["DialogDescription"] --> u0["AlertDialog.Description"]
  c --> u1["Dialog.Description"]
  c --> u2["Drawer.Description"]
```

**Components built on DialogDescription**

- [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md)
- [Dialog.Description](../rhodist-pilot-spark-web/spark-ui-components-dialog-description.md)
- [Drawer.Description](../rhodist-pilot-spark-web/spark-ui-components-drawer-description.md)

## Similarity

```mermaid
quadrantChart
    title DialogDescription
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DialogDescription · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Description: [0.66, 0.40]
    AlertDialogDescription: [0.66, 0.40]
    AvatarFallback: [0.66, 0.67]
    CardTexts · spark-catalog: [0.66, 0.24]
    CardTexts · spark-catalog: [0.66, 0.24]
    CardTexts · spark-catalog: [0.66, 0.24]
    Dialog.Description: [0.66, 0.40]
    DialogDescription · radix-ui/react-dialog: [0.66, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | — |
| [AlertDialogDescription](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are text. Both have text that can show content. | — |
| [AvatarFallback](base-ui-react-avatarfallback.md) | @base-ui/react | React | 89.2 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-examples-samples-toggles-radiobuttonexamples-dc630b69-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-switchexamples-3c179788-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [Dialog.Description](../rhodist-pilot-spark-web/spark-ui-components-dialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | — |
| [DialogDescription · @radix-ui/react-dialog](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogdescription.md) | @radix-ui/react-dialog | React | 73.2 | Both are text. Both have text that can show content. | — |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
