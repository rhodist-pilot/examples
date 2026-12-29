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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: Feedback, Copy, Item, Audio, items, onClick, dropdownProps, fadeIn, fadeInLeft, variant, prefixCls, classNames, rootClassName, className, styles, style. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: Feedback, Copy, Item, Audio. Show a fallback when one is missing, or declare its type. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 13 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 247.1 KB of code from outside its repository, mostly from @ant-design/cssinjs, @rc-component/util, @rc-component/motion. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 45.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input count.** The component takes 16 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
