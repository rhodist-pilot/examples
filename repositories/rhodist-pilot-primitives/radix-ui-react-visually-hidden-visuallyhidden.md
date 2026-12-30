---
name: VisuallyHidden
repository: rhodist-pilot/primitives
source: packages/react/visually-hidden/src/visually-hidden.tsx
framework: React
written or installed: written
owner: none
score: 76.9
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.2.13
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# VisuallyHidden

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title VisuallyHidden
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["VisuallyHidden"]{1.0000, 1.0000, 0.1000, 0.4000, 1.0000, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.span"] --> c["VisuallyHidden"]
  c --> u0["AccessibleIcon"]
  c --> u1["NavigationMenuTrigger"]
  c --> u2["Toast"]
  c --> u3["ToastViewport"]
  c --> u4["TooltipContent"]
```

**Components built on VisuallyHidden**

- [AccessibleIcon](radix-ui-react-accessible-icon-accessibleicon.md)
- [NavigationMenuTrigger](radix-ui-react-navigation-menu-navigationmenutrigger.md)
- [Toast](radix-ui-react-toast-toast.md)
- [ToastViewport](radix-ui-react-toast-toastviewport.md)
- [TooltipContent](radix-ui-react-tooltip-tooltipcontent.md)

## Similarity

```mermaid
quadrantChart
    title VisuallyHidden
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    VisuallyHidden: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Description: [0.66, 0.44]
    AlertDialogDescription: [0.66, 0.44]
    AvatarFallback: [0.66, 0.72]
    CardTexts · spark-catalog: [0.66, 0.27]
    CardTexts · spark-catalog: [0.66, 0.27]
    CardTexts · spark-catalog: [0.66, 0.27]
    Dialog.Description: [0.66, 0.44]
    DialogDescription: [0.66, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | — |
| [AlertDialogDescription](radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are text. Both have text that can show content. | — |
| [AvatarFallback](../mui-base-ui/base-ui-react-avatarfallback.md) | @base-ui/react | React | 90.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-examples-samples-toggles-radiobuttonexamples-dc630b69-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [CardTexts · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-switchexamples-3c179788-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | — |
| [Dialog.Description](../rhodist-pilot-spark-web/spark-ui-components-dialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | — |
| [DialogDescription](../mui-base-ui/base-ui-react-dialogdescription.md) | @base-ui/react | React | 80.3 | Both are text. Both have text that can show content. | — |
