---
name: Actions
repository: ant-design/x
source: es/actions/index.js
framework: React
written or installed: installed
owner: none
score: 72.7
findings:
  - component description
  - composed content
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - required input defaults
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Actions

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Actions
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Actions"]{1.0000, 1.0000, 0.8546, 0.0000, 0.5000, 0.9167, 1.0000, 0.0000, 0.3333, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: Feedback, Copy, Item, Audio, items, onClick, dropdownProps, fadeIn, fadeInLeft, variant, prefixCls, classNames, rootClassName, className, styles, style. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'Feedback', 'Copy', 'Item', 'Audio', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 247.1 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 45612 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input count.** The component takes 16 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ActionsContext.Provider"] --> c["Actions"]
  p1["CSSMotion"] --> c
  p2["Item"] --> c
  c --> u0["Mermaid"]
```

**Components built on Actions**

- [Mermaid](ant-design-x-mermaid.md)

## Similarity

```mermaid
quadrantChart
    title Actions
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Actions: [0.93, 0.50] radius: 8, color: #1a7f37
    AccessibleAnimationModifier: [0.30, 0.57]
    BackHandler: [0.30, 0.50]
    CheckboxDemo: [0.30, 0.25]
    ClockFace: [0.30, 0.53]
    ComboBoxFilterScenario: [0.30, 0.17]
    CommonGroup: [0.30, 0.75]
    ConfigurationItemView: [0.30, 0.76]
    ConfiguredHighlightedCard: [0.30, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccessibleAnimationModifier](../rhodist-pilot-spark-ios/sparkcommon-accessibleanimationmodifier.md) | SparkCommon | SwiftUI | 77.1 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in AccessibleAnimationModifier: what it is for and what it is made of. |
| [BackHandler](../androidx-activity/activity-compose-backhandler.md) | activity-compose | Jetpack Compose | 72.9 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in BackHandler: what it is for and what it is made of. |
| [CheckboxDemo](../rhodist-pilot-bits-ui/docs-checkboxdemo.md) | docs | Svelte | 57.5 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in CheckboxDemo: what it is for and what it is made of. |
| [ClockFace](../compose-material3/material3-clockface.md) | material3 | Jetpack Compose | 74.7 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in ClockFace: what it is for and what it is made of. |
| [ComboBoxFilterScenario](../rhodist-pilot-spark-android/spark-catalog-comboboxfilterscenario.md) | spark-catalog | Jetpack Compose | 52.7 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in ComboBoxFilterScenario: what it is for and what it is made of. |
| [CommonGroup](../rhodist-pilot-spark-ios/sparkcomponentselectioncontrols-commongroup.md) | SparkComponentSelectionControls | SwiftUI | 87.6 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in CommonGroup: what it is for and what it is made of. |
| [ConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-configurationitemview.md) | SparkDemo | SwiftUI | 88.6 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in ConfigurationItemView: what it is for and what it is made of. |
| [ConfiguredHighlightedCard](../rhodist-pilot-spark-android/spark-catalog-configuredhighlightedcard.md) | spark-catalog | Jetpack Compose | 68.0 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in ConfiguredHighlightedCard: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
