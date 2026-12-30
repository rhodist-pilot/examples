---
name: Toggle
repository: mui/base-ui
source: toggle/Toggle.mjs
framework: React
written or installed: installed
author: MUI Team
score: 82.72
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - simple functions
very similar components:
  - Toggle · @radix-ui/react-toggle
  - ToggleGroup.Toggle
  - VueSwitch
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Toggle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Toggle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["Toggle"]{1.0000, 1.0000, 1.0000, 0.0000, 0.8572, 0.8542, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Toggle.mjs:26`: Variable 'form' is declared but never used. Unused variables should start with a '\_'.
  - `Toggle.mjs:31`: Variable 'type' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositeItem"] --> c["Toggle"]
  c --> u0["ToggleGroup.Toggle"]
```

**Components built on Toggle**

- [ToggleGroup.Toggle](../rhodist-pilot-spark-web/spark-ui-components-togglegroup-toggle.md)

## Similarity

```mermaid
quadrantChart
    title Toggle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Toggle · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    ToggleGroup.Toggle: [0.85, 0.49]
    Toggle · radix-ui/react-toggle: [0.82, 0.57]
    VueSwitch: [0.78, 0.44]
    Toggle · bits-ui: [0.67, 0.33]
    ToastAction: [0.54, 0.55]
    AlertDialog.Action: [0.51, 0.46]
    AlertDialog.Cancel: [0.51, 0.46]
    AlertDialogAction: [0.51, 0.34]
```

The most similar is ToggleGroup.Toggle. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToggleGroup.Toggle](../rhodist-pilot-spark-web/spark-ui-components-togglegroup-toggle.md) | @spark-ui/components | React | 82.0 | Both are buttons. Both can appear only sometimes, and have a button that can stay pressed, show content and be pressed. | — |
| [Toggle · @radix-ui/react-toggle](../rhodist-pilot-primitives/radix-ui-react-toggle-toggle.md) | @radix-ui/react-toggle | React | 86.8 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only this one can appear only sometimes. |
| [VueSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-vueswitch.md) | @fixture/feature-stated-role | Vue | 79.2 | Both are buttons. Both have a button that can stay pressed, show content and be pressed. | Only this one can appear only sometimes. Only VueSwitch has room for content in a button. |
| [Toggle · bits-ui](../rhodist-pilot-bits-ui/bits-ui-toggle.md) | bits-ui | Svelte | 72.7 | Both are buttons. Both can appear only sometimes, and have a button that can stay pressed, show content and be pressed. | Only Toggle · bits-ui has a button that can be disabled, and has room for content in a button and room for content. |
| [ToastAction](base-ui-react-toastaction.md) | @base-ui/react | React | 85.5 | Both are buttons. Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has a button that can stay pressed. |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can stay pressed. |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can stay pressed. |
| [AlertDialogAction](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | Only this one can appear only sometimes, and has a button that can stay pressed. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
