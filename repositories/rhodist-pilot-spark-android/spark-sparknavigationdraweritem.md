---
name: SparkNavigationDrawerItem
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationDrawerItem.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 83.19
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - text overflow handling
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkNavigationDrawerItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkNavigationDrawerItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkNavigationDrawerItem"]{1.0000, 1.0000, 0.7571, 0.3750, 0.8923, 0.0000, 1.0000, 1.0000, 0.6667, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: label, selected, onClick, modifier, icon, badge, shape, colors, interactionSource. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: badge (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NavigationDrawerItem · spark"] --> c["SparkNavigationDrawerItem"]
  c --> u0["NavigationDrawerItem · spark"]
```

**Components built on SparkNavigationDrawerItem**

- [NavigationDrawerItem · spark](spark-navigationdraweritem.md)

## Similarity

```mermaid
quadrantChart
    title SparkNavigationDrawerItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkNavigationDrawerItem: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yKbd: [0.35, 0.03]
    A11yTag: [0.35, 0.03]
    AccessibleIcon: [0.35, 0.39]
    AlertDialog.Description: [0.35, 0.33]
    AlertDialogDescription: [0.35, 0.34]
    Avatar: [0.35, 0.32]
    AvatarFallback: [0.35, 0.62]
    AvatarRoot: [0.35, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yKbd](../rhodist-pilot-spark-web/spark-a11ykbd.md) | spark | React | 54.6 | Both have text that can show content. | Not found in this one: what it is for. |
| [A11yTag](../rhodist-pilot-spark-web/spark-a11ytag.md) | spark | React | 54.6 | Both have text that can show content. | Not found in this one: what it is for. |
| [AccessibleIcon](../rhodist-pilot-primitives/radix-ui-react-accessible-icon-accessibleicon.md) | @radix-ui/react-accessible-icon | React | 76.7 | Both have text that can show content. | Not found in either: what it is for. |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both have text that can show content. | Not found in this one: what it is for. |
| [AlertDialogDescription](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have text that can show content. | Not found in this one: what it is for. |
| [Avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatar.md) | @radix-ui/react-avatar | React | 72.5 | Both have text that can show content. | Not found in either: what it is for. |
| [AvatarFallback](../mui-base-ui/base-ui-react-avatarfallback.md) | @base-ui/react | React | 90.3 | Both have text that can show content. | Not found in this one: what it is for. |
| [AvatarRoot](../mui-base-ui/base-ui-react-avatarroot.md) | @base-ui/react | React | 81.4 | Both have text that can show content. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
