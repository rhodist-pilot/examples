---
name: Avatar
repository: rhodist-pilot/primitives
source: packages/react/avatar/src/avatar.tsx
framework: React
written or installed: written
owner: none
score: 72.47
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 1.3.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Avatar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Avatar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Avatar"]{1.0000, 0.8000, 0.0714, 0.7400, 0.7143, 0.9167, 1.0000, 0.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeAvatar. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Primitive.span"] --> c["Avatar"]
```

## Similarity

```mermaid
quadrantChart
    title Avatar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Avatar: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Description: [0.51, 0.51]
    AlertDialogDescription: [0.51, 0.51]
    AvatarFallback: [0.51, 0.80]
    AvatarRoot: [0.51, 0.65]
    BadgeUIView: [0.51, 0.60]
    BitsConfigTest: [0.51, 0.44]
    CardContent · spark-catalog: [0.51, 0.35]
    CardContent · spark-catalog: [0.51, 0.35]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both have text that can show content. | Not found in this one: what it is for. |
| [AlertDialogDescription](radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have text that can show content. | Not found in this one: what it is for. |
| [AvatarFallback](../mui-base-ui/base-ui-react-avatarfallback.md) | @base-ui/react | React | 90.3 | Both have text that can show content. | Not found in this one: what it is for. |
| [AvatarRoot](../mui-base-ui/base-ui-react-avatarroot.md) | @base-ui/react | React | 81.4 | Both have text that can show content. | Not found in either: what it is for. |
| [BadgeUIView](../rhodist-pilot-spark-ios/spark-badgeuiview.md) | Spark | UIKit | 78.2 | Both have text that can show content. | Not found in either: what it is for. |
| [BitsConfigTest](../rhodist-pilot-bits-ui/tests-bitsconfigtest.md) | tests | Svelte | 69.0 | Both have text that can show content. | Not found in either: what it is for. |
| [CardContent · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md) | spark-catalog | Jetpack Compose | 63.3 | Both have text that can show content. | Not found in either: what it is for. |
| [CardContent · spark-catalog](../rhodist-pilot-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) | spark-catalog | Jetpack Compose | 63.3 | Both have text that can show content. | Not found in either: what it is for. |
