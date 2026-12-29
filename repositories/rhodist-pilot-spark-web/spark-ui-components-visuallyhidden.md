---
name: VisuallyHidden
repository: rhodist-pilot/spark-web
source: packages/components/src/visually-hidden/VisuallyHidden.tsx
framework: React
written or installed: written
owner: none
score: 68.19
findings:
  - border tokens
  - component description
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - spacing tokens
  - theme compatibility
  - tree shakability
  - usage examples
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# VisuallyHidden

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title VisuallyHidden
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["VisuallyHidden"]{0.3711, 0.9167, 0.6250, 0.7000, 0.1667, 0.9167, 0.8819, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Hardcoded values.** The styles contain 2 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has only 2 usage examples. Add examples of common uses. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["VisuallyHidden"] --> u0["A11yVisuallyHidden"]
  c --> u1["Combobox.Input"]
  c --> u2["Dropdown.Trigger"]
  c --> u3["Icon"]
  c --> u4["Skeleton"]
  c --> u5["Spinner"]
```

**Components built on VisuallyHidden**

- [A11yVisuallyHidden](spark-a11yvisuallyhidden.md)
- [Combobox.Input](spark-ui-components-combobox-input.md)
- [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md)
- [Icon](spark-ui-components-icon.md)
- [Skeleton](spark-ui-components-skeleton.md)
- [Spinner](spark-ui-components-spinner.md)

## Similarity

```mermaid
quadrantChart
    title VisuallyHidden
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    VisuallyHidden: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Description: [0.66, 0.58]
    AlertDialogDescription: [0.66, 0.59]
    AvatarFallback: [0.66, 0.87]
    CardTexts · spark-catalog: [0.66, 0.42]
    CardTexts · spark-catalog: [0.66, 0.42]
    CardTexts · spark-catalog: [0.66, 0.42]
    Dialog.Description: [0.66, 0.58]
    DialogDescription: [0.66, 0.70]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Description](spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | — |
| [AlertDialogDescription](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are text. Both have text that can show content. | — |
| [AvatarFallback](../mui-base-ui/base-ui-react-avatarfallback.md) | @base-ui/react | React | 90.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-examples-samples-toggles-radiobuttonexamples-dc630b69-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-switchexamples-3c179788-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [Dialog.Description](spark-ui-components-dialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | — |
| [DialogDescription](../mui-base-ui/base-ui-react-dialogdescription.md) | @base-ui/react | React | 80.3 | Both are text. Both have text that can show content. | — |
