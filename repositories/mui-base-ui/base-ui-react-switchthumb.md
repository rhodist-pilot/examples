---
name: SwitchThumb
repository: mui/base-ui
source: switch/thumb/SwitchThumb.mjs
framework: React
written or installed: installed
author: MUI Team
score: 88.66
findings:
  - few runtime dependencies
  - input defaults
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SwitchThumb

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SwitchThumb
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["SwitchThumb"]{1.0000, 0.8000, 1.0000, 0.8572, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `SwitchThumb.mjs:16`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SwitchThumb.mjs:17`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SwitchThumb.mjs:18`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["SwitchThumb"] --> u0["SwitchInput"]
```

**Components built on SwitchThumb**

- [SwitchInput](../rhodist-pilot-spark-web/spark-ui-components-switchinput.md)

## Similarity

```mermaid
quadrantChart
    title SwitchThumb
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SwitchThumb: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Description: [0.66, 0.24]
    AlertDialogDescription: [0.66, 0.24]
    AvatarFallback: [0.66, 0.53]
    CardTexts · spark-catalog: [0.66, 0.08]
    CardTexts · spark-catalog: [0.66, 0.08]
    CardTexts · spark-catalog: [0.66, 0.08]
    Dialog.Description: [0.66, 0.24]
    DialogDescription: [0.66, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | — |
| [AlertDialogDescription](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are text. Both have text that can show content. | — |
| [AvatarFallback](base-ui-react-avatarfallback.md) | @base-ui/react | React | 90.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-examples-samples-toggles-radiobuttonexamples-dc630b69-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-switchexamples-3c179788-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [Dialog.Description](../rhodist-pilot-spark-web/spark-ui-components-dialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | — |
| [DialogDescription](base-ui-react-dialogdescription.md) | @base-ui/react | React | 80.3 | Both are text. Both have text that can show content. | — |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
