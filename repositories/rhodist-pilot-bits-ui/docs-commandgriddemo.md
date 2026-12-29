---
name: CommandGridDemo
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/command-grid-demo.svelte
framework: Svelte
written or installed: written
owner: none
score: 57.09
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - error containment
  - import hygiene
  - pluralization
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CommandGridDemo

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CommandGridDemo
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CommandGridDemo"]{1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.5000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 225.1 KB of code from outside its repository, mostly from tailwind-variants, tailwind-merge, phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ArrowLeft"] --> c["CommandGridDemo"]
  p1["Button"] --> c
  p2["Command.Empty"] --> c
  p3["Command.Group"] --> c
  p4["Command.GroupHeading"] --> c
  p5["Command.GroupItems"] --> c
  p6["Command.Input"] --> c
  p7["Command.Item"] --> c
  p8["Command.List"] --> c
  p9["Command.Root"] --> c
  p10["1 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CommandGridDemo
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CommandGridDemo: [0.93, 0.50] radius: 8, color: #1a7f37
    ToastAction: [0.65, 0.97]
    ThemeSwitcher: [0.60, 0.62]
    AlertDialogAction: [0.60, 0.64]
    AlertDialogCancel: [0.60, 0.66]
    ComboboxTrigger: [0.60, 0.66]
    AppearExample: [0.59, 0.43]
    AlertDialog.Action: [0.59, 0.89]
    AlertDialog.Cancel: [0.59, 0.89]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToastAction](../mui-base-ui/base-ui-react-toastaction.md) | @base-ui/react | React | 85.5 | Both can appear only sometimes, and have a button that can show content and be pressed. | Not found in this one: what it is for. |
| [ThemeSwitcher](docs-themeswitcher.md) | docs | Svelte | 64.1 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only ThemeSwitcher has text. Not found in either: what it is for. |
| [AlertDialogAction](bits-ui-alertdialogaction.md) | bits-ui | Svelte | 65.6 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only AlertDialogAction has room for content in a button and room for content. Not found in this one: what it is for. |
| [AlertDialogCancel](bits-ui-alertdialogcancel.md) | bits-ui | Svelte | 66.6 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only AlertDialogCancel has room for content in a button and room for content. Not found in this one: what it is for. |
| [ComboboxTrigger](bits-ui-comboboxtrigger.md) | bits-ui | Svelte | 66.6 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only ComboboxTrigger has room for content in a button and room for content. Not found in this one: what it is for. |
| [AppearExample](../rhodist-pilot-headlessui/playground-react-appearexample.md) | playground-react | React | 52.7 | Both can appear only sometimes, and have a button that can show content and be pressed. | Only AppearExample has text and room for content. Not found in either: what it is for. |
| [AlertDialog.Action](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-action.md) | @spark-ui/components | React | 80.5 | Both have a button that can show content and be pressed. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [AlertDialog.Cancel](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-cancel.md) | @spark-ui/components | React | 80.5 | Both have a button that can show content and be pressed. | Only this one can appear only sometimes. Not found in this one: what it is for. |
