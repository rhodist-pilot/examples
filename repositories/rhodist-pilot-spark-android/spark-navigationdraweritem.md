---
name: NavigationDrawerItem
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationDrawerItem.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 88.35
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NavigationDrawerItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationDrawerItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NavigationDrawerItem"]{1.0000, 1.0000, 0.7500, 0.5937, 0.8923, 0.3334, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: shape. Say what each one controls, which values it accepts and its default. _Effort: small._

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
  p0["SparkNavigationDrawerItem · spark"] --> c["NavigationDrawerItem"]
  c --> u0["SparkNavigationDrawerItem · spark"]
```

**Components built on NavigationDrawerItem**

- [SparkNavigationDrawerItem · spark](spark-sparknavigationdraweritem.md)

## Similarity

```mermaid
quadrantChart
    title NavigationDrawerItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationDrawerItem: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yKbd: [0.35, 0.03]
    A11yTag: [0.35, 0.03]
    AccessibleIcon: [0.35, 0.31]
    AlertDialog.Description: [0.35, 0.25]
    AlertDialogDescription: [0.35, 0.25]
    Avatar: [0.35, 0.24]
    AvatarFallback: [0.35, 0.53]
    AvatarRoot: [0.35, 0.38]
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
