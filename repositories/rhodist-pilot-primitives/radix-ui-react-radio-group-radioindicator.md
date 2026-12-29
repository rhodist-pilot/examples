---
name: RadioIndicator
repository: rhodist-pilot/primitives
source: packages/react/radio-group/src/radio.tsx
framework: React
written or installed: written
owner: none
score: 64.53
findings:
  - component description
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - spacing tokens
  - state coverage
  - theme compatibility
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.5.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RadioIndicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioIndicator
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["RadioIndicator"]{0.2743, 0.8000, 0.2143, 0.8200, 0.5715, 0.9864, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeRadio. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 9 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 304 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Presence"] --> c["RadioIndicator"]
  p1["Primitive.span"] --> c
  c --> u0["RadioGroupIndicator"]
```

**Components built on RadioIndicator**

- [RadioGroupIndicator](radix-ui-react-radio-group-radiogroupindicator.md)

## Similarity

```mermaid
quadrantChart
    title RadioIndicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioIndicator: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Description: [0.51, 0.65]
    AlertDialogDescription: [0.51, 0.65]
    Avatar: [0.51, 0.63]
    AvatarFallback: [0.51, 0.93]
    AvatarRoot: [0.51, 0.78]
    BadgeUIView: [0.51, 0.73]
    BitsConfigTest: [0.51, 0.57]
    CardContent: [0.51, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both have text that can show content. | Not found in this one: what it is for. |
| [AlertDialogDescription](radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have text that can show content. | Not found in this one: what it is for. |
| [Avatar](radix-ui-react-avatar-avatar.md) | @radix-ui/react-avatar | React | 72.5 | Both have text that can show content. | Not found in either: what it is for. |
| [AvatarFallback](../mui-base-ui/base-ui-react-avatarfallback.md) | @base-ui/react | React | 90.3 | Both have text that can show content. | Not found in this one: what it is for. |
| [AvatarRoot](../mui-base-ui/base-ui-react-avatarroot.md) | @base-ui/react | React | 81.4 | Both have text that can show content. | Not found in either: what it is for. |
| [BadgeUIView](../rhodist-pilot-spark-ios/spark-badgeuiview.md) | Spark | UIKit | 78.2 | Both have text that can show content. | Not found in either: what it is for. |
| [BitsConfigTest](../rhodist-pilot-bits-ui/tests-bitsconfigtest.md) | tests | Svelte | 69.0 | Both have text that can show content. | Not found in either: what it is for. |
| [CardContent](../rhodist-pilot-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md) | spark-catalog | Jetpack Compose | 63.3 | Both have text that can show content. | Not found in either: what it is for. |
