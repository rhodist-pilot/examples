---
name: Element
repository: rhodist-pilot/ant-design
source: components/skeleton/Element.tsx
framework: React
written or installed: written
owner: none
score: 74.42
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Element

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Element
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Element"]{1.0000, 0.6000, 0.2460, 0.8800, 0.5000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, style, shape, active, classNames, styles. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 27.7 KB of code from outside its repository, most of it from @rc-component/util, is-mobile, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Element"] --> u0["Skeleton"]
  c --> u1["Skeleton.Avatar"]
  c --> u2["Skeleton.Button"]
  c --> u3["Skeleton.Input"]
```

**Components built on Element**

- [Skeleton](antd-skeleton.md)
- [Skeleton.Avatar](antd-skeleton-avatar.md)
- [Skeleton.Button](antd-skeleton-button.md)
- [Skeleton.Input](antd-skeleton-input.md)

## Similarity

```mermaid
quadrantChart
    title Element
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Element: [0.93, 0.50] radius: 8, color: #1a7f37
    A11YLabel: [0.27, 0.49]
    AlertDialog.Description: [0.27, 0.48]
    AlertDialogDescription: [0.27, 0.48]
    AvatarFallback · base-ui/react: [0.27, 0.76]
    AvatarFallback · radix-ui/react-avatar: [0.27, 0.47]
    BadgeView: [0.27, 0.68]
    BitsConfigDirectionTest: [0.27, 0.43]
    CardTexts: [0.27, 0.32]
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

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
