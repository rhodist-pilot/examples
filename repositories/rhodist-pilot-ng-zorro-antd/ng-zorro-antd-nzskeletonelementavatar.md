---
name: NzSkeletonElementAvatar
repository: rhodist-pilot/ng-zorro-antd
source: components/skeleton/skeleton-element.component.ts
framework: Angular
written or installed: written
owner: "@wenqi73"
score: 75.93
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzSkeletonElementAvatar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSkeletonElementAvatar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzSkeletonElementAvatar"]{1.0000, 1.0000, 0.0000, 0.4000, 0.5952, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzShape, nzSize. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["NzSkeletonElementAvatar"] --> u0["NzSkeleton"]
```

**Components built on NzSkeletonElementAvatar**

- [NzSkeleton](ng-zorro-antd-nzskeleton.md)

## Similarity

```mermaid
quadrantChart
    title NzSkeletonElementAvatar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSkeletonElementAvatar: [0.93, 0.50] radius: 8, color: #1a7f37
    A11YLabel: [0.27, 0.46]
    AlertDialog.Description: [0.27, 0.46]
    AlertDialogDescription: [0.27, 0.46]
    AvatarFallback · base-ui/react: [0.27, 0.74]
    AvatarFallback · radix-ui/react-avatar: [0.27, 0.44]
    BadgeView: [0.27, 0.66]
    BitsConfigDirectionTest: [0.27, 0.41]
    CardTexts: [0.27, 0.29]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11YLabel](../rhodist-pilot-spark-ios/spark-a11ylabel.md) | Spark | UIKit | 73.7 | Both are text. Both have text. | — |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text. | Only AlertDialog.Description has text that can show content. |
| [AlertDialogDescription](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are text. Both have text. | Only AlertDialogDescription has text that can show content. |
| [AvatarFallback · @base-ui/react](../mui-base-ui/base-ui-react-avatarfallback.md) | @base-ui/react | React | 90.3 | Both are text. Both have text. | Only AvatarFallback · @base-ui/react has text that can show content. |
| [AvatarFallback · @radix-ui/react-avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 72.5 | Both are text. Both have text. | Only AvatarFallback · @radix-ui/react-avatar can appear only sometimes, and has text that can show content. |
| [BadgeView](../rhodist-pilot-spark-ios/sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 85.4 | Both are text. Both have text. | Only BadgeView can appear only sometimes. |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both are text. Both have text. | Only BitsConfigDirectionTest can appear only sometimes, and has text that can show content. |
| [CardTexts](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text. | Only CardTexts has text that can show content. |
