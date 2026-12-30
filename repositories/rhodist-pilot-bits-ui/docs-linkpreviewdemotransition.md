---
name: LinkPreviewDemoTransition
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/link-preview-demo-transition.svelte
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
rhodist version: source-253f0ffe9790
---

# LinkPreviewDemoTransition

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LinkPreviewDemoTransition
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["LinkPreviewDemoTransition"]{1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 6 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 7.0 KB of code from outside its repository, mostly from phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Avatar.Fallback"] --> c["LinkPreviewDemoTransition"]
  p1["Avatar.Image"] --> c
  p2["Avatar.Root"] --> c
  p3["CalendarBlank"] --> c
  p4["LinkPreview.Content"] --> c
  p5["LinkPreview.Root"] --> c
  p6["LinkPreview.Trigger"] --> c
  p7["MapPin"] --> c
```

## Similarity

```mermaid
quadrantChart
    title LinkPreviewDemoTransition
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LinkPreviewDemoTransition: [0.93, 0.50] radius: 8, color: #1a7f37
    CollapsibleDemoTransitions: [0.34, 0.50]
    Skeleton: [0.32, 0.97]
    BadgeView: [0.30, 0.97]
    ComboboxDemo: [0.30, 0.44]
    ComboboxDemoAutoScrollDelay: [0.30, 0.44]
    ComboboxDemoTransition: [0.30, 0.44]
    ContextMenuDemoTransition: [0.30, 0.50]
    DatePickerTitle: [0.30, 0.83]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CollapsibleDemoTransitions](docs-collapsibledemotransitions.md) | docs | Svelte | 57.5 | Both can appear only sometimes, and have a heading. | Only this one has text. Not found in either: what it is for. |
| [Skeleton](../rhodist-pilot-ant-design/antd-skeleton.md) | antd | React | 85.9 | Both can appear only sometimes, and have a heading and text. | Only Skeleton has a list item in a list and a list. Not found in either: what it is for. |
| [BadgeView](../rhodist-pilot-spark-ios/sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 88.5 | Both can appear only sometimes, and have text. | Only this one has a heading. Not found in this one: what it is for. |
| [ComboboxDemo](docs-comboboxdemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text. | Only this one has a heading. Not found in either: what it is for. |
| [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text. | Only this one has a heading. Not found in either: what it is for. |
| [ComboboxDemoTransition](docs-comboboxdemotransition.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text. | Only this one has a heading. Not found in either: what it is for. |
| [ContextMenuDemoTransition](docs-contextmenudemotransition.md) | docs | Svelte | 57.5 | Both can appear only sometimes, and have text. | Only this one has a heading. Not found in either: what it is for. |
| [DatePickerTitle](../compose-material3/material3-datepickertitle.md) | material3 | Jetpack Compose | 77.3 | Both can appear only sometimes, and have text. | Only this one has a heading. Not found in this one: what it is for. |
