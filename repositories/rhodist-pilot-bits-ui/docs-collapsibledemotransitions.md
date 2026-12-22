---
name: CollapsibleDemoTransitions
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/collapsible-demo-transitions.svelte
framework: Svelte
written or installed: written
owner: none
score: 57.54
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# CollapsibleDemoTransitions

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CollapsibleDemoTransitions
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["CollapsibleDemoTransitions"]{1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 4 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 3.2 KB of code from outside its repository, most of it from phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CaretUpDown"] --> c["CollapsibleDemoTransitions"]
  p1["Collapsible.Content"] --> c
  p2["Collapsible.Root"] --> c
  p3["Collapsible.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CollapsibleDemoTransitions
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CollapsibleDemoTransitions: [0.93, 0.50] radius: 8, color: #1a7f37
    LinkPreviewDemoTransition: [0.34, 0.50]
    AccessibleAnimationModifier: [0.30, 0.83]
    BackHandler: [0.30, 0.76]
    CheckboxDemo: [0.30, 0.50]
    ClockFace: [0.30, 0.79]
    ComboBoxFilterScenario: [0.30, 0.42]
    CommonGroup: [0.30, 0.97]
    ConfigurationItemView: [0.30, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [LinkPreviewDemoTransition](docs-linkpreviewdemotransition.md) | docs | Svelte | 57.5 | Both can appear only sometimes, and have a heading. | Only LinkPreviewDemoTransition has text. Not found in either: what it is for. |
| [AccessibleAnimationModifier](../rhodist-pilot-spark-ios/sparkcommon-accessibleanimationmodifier.md) | SparkCommon | SwiftUI | 77.1 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in AccessibleAnimationModifier: what it is for and what it is made of. |
| [BackHandler](../androidx-activity/activity-compose-backhandler.md) | activity-compose | Jetpack Compose | 72.9 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in BackHandler: what it is for and what it is made of. |
| [CheckboxDemo](docs-checkboxdemo.md) | docs | Svelte | 57.5 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in CheckboxDemo: what it is for and what it is made of. |
| [ClockFace](../compose-material3/material3-clockface.md) | material3 | Jetpack Compose | 74.7 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in ClockFace: what it is for and what it is made of. |
| [ComboBoxFilterScenario](../rhodist-pilot-spark-android/spark-catalog-comboboxfilterscenario.md) | spark-catalog | Jetpack Compose | 52.7 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in ComboBoxFilterScenario: what it is for and what it is made of. |
| [CommonGroup](../rhodist-pilot-spark-ios/sparkcomponentselectioncontrols-commongroup.md) | SparkComponentSelectionControls | SwiftUI | 87.6 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in CommonGroup: what it is for and what it is made of. |
| [ConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-configurationitemview.md) | SparkDemo | SwiftUI | 88.6 | Both can appear only sometimes. | Not found in this one: what it is for. Not found in ConfigurationItemView: what it is for and what it is made of. |
