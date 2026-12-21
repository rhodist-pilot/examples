---
name: ToolbarButton
repository: mui/base-ui
source: toolbar/button/ToolbarButton.mjs
framework: React
written or installed: installed
author: MUI Team
score: 92.13
findings:
  - composed content
  - few runtime dependencies
  - few todos
  - import hygiene
  - input defaults
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ToolbarButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToolbarButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ToolbarButton"]{1.0000, 1.0000, 0.8889, 1.0000, 0.8572, 0.9000, 1.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["CompositeItem"] --> c["ToolbarButton"]
```

## Similarity

```mermaid
quadrantChart
    title ToolbarButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToolbarButton: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionMultiTestControlled: [0.28, 0.26]
    AccordionSingleTestControlled: [0.28, 0.22]
    AccordionTrigger · base-ui/react: [0.28, 0.33]
    AccordionTrigger · radix-ui/react-accordion: [0.28, 0.22]
    AddButton: [0.28, 0.17]
    AlertDialog.Action: [0.28, 0.31]
    AlertDialog.Cancel: [0.28, 0.31]
    AlertDialogAction: [0.28, 0.19]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both are buttons. Both have a button. | Only AccordionMultiTestControlled can appear only sometimes and show content, and has a button that can be pressed. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both are buttons. Both have a button. | Only AccordionSingleTestControlled can appear only sometimes and show content, and has a button that can be pressed. |
| [AccordionTrigger · @base-ui/react](base-ui-react-accordiontrigger.md) | @base-ui/react | React | 81.9 | Both are buttons. Both have a button. | Only AccordionTrigger · @base-ui/react has a button that can control another part, open and close and show content. |
| [AccordionTrigger · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both are buttons. Both have a button. | Only AccordionTrigger · @radix-ui/react-accordion has a button that can control another part, open and close and be disabled. |
| [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) | @rc-component/tabs | React | 72.6 | Both are buttons. Both have a button. | Only AddButton has a button that can carry a label, show content and be pressed. |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button. | Only AlertDialog.Action has a button that can show content and be pressed. |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button. | Only AlertDialog.Cancel has a button that can show content and be pressed. |
| [AlertDialogAction](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button. | Only AlertDialogAction has a button that can show content and be pressed. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
