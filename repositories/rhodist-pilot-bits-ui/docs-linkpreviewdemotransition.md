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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 6 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 7.0 KB of code from outside its repository, most of it from phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
    BadgeView: [0.30, 0.96]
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
| [BadgeView](../rhodist-pilot-spark-ios/sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 85.4 | Both can appear only sometimes, and have text. | Only this one has a heading. Not found in this one: what it is for. |
| [ComboboxDemo](docs-comboboxdemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text. | Only this one has a heading. Not found in either: what it is for. |
| [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text. | Only this one has a heading. Not found in either: what it is for. |
| [ComboboxDemoTransition](docs-comboboxdemotransition.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text. | Only this one has a heading. Not found in either: what it is for. |
| [ContextMenuDemoTransition](docs-contextmenudemotransition.md) | docs | Svelte | 57.5 | Both can appear only sometimes, and have text. | Only this one has a heading. Not found in either: what it is for. |
| [DatePickerTitle](../compose-material3/material3-datepickertitle.md) | material3 | Jetpack Compose | 77.3 | Both can appear only sometimes, and have text. | Only this one has a heading. Not found in this one: what it is for. |
