---
name: Button
repository: rhodist-pilot/headlessui
source: playgrounds/react/components/button.tsx
framework: React
written or installed: written
owner: none
score: 59.06
findings:
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - no known vulnerabilities
  - null tolerance
  - small dependency tree
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - AlertDialog.Action
  - AlertDialog.Cancel
  - AlertDialogAction
  - AlertDialogCancel
  - Button · @base-ui/react
  - Button · @repo/ssr-testing
  - Button · @repo/ssr-testing
  - Dialog.Close
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Button

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Button"]{1.0000, 1.0000, 0.8333, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, className. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Button"] --> u0["App · playground-react"]
  c --> u1["App · playground-react"]
  c --> u2["App · playground-react"]
  c --> u3["AppearExample"]
  c --> u4["DialogFocusIssue"]
  c --> u5["Home · playground-react"]
  c --> u6["Home · playground-react"]
  c --> u7["Home · playground-react"]
```

**Components built on Button**

- [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md)
- [App · playground-react](playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md)
- [App · playground-react](playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md)
- [AppearExample](playground-react-appearexample.md)
- [DialogFocusIssue](playground-react-dialogfocusissue.md)
- [Home · playground-react](playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md)
- [Home · playground-react](playground-react-playgrounds-react-page-examples-dialog-dialog-home.md)
- [Home · playground-react](playground-react-playgrounds-react-page-examples-popover-popover-home.md)

## Similarity

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Button · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Action: [0.80, 0.86]
    AlertDialog.Cancel: [0.80, 0.86]
    AlertDialogAction: [0.80, 0.74]
    AlertDialogCancel: [0.80, 0.74]
    Button · base-ui/react: [0.80, 0.97]
    Button · repo/ssr-testing: [0.80, 0.55]
    Button · repo/ssr-testing: [0.80, 0.55]
    Dialog.Close: [0.80, 0.86]
```

The most similar is AlertDialog.Action. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [AlertDialogAction](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [AlertDialogCancel](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · @base-ui/react](../mui-base-ui/base-ui-react-button.md) | @base-ui/react | React | 88.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-button.md) | @repo/ssr-testing | React | 62.0 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Button · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-button.md) | @repo/ssr-testing | React | 62.0 | Both are buttons. Both have a button that can show content and be pressed. | — |
| [Dialog.Close](../rhodist-pilot-spark-web/spark-ui-components-dialog-close.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both have a button that can show content and be pressed. | — |
