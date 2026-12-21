---
name: ContextMenuDemoTransition
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/context-menu-demo-transition.svelte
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

# ContextMenuDemoTransition

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ContextMenuDemoTransition
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["ContextMenuDemoTransition"]{1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.3750, 1.0000}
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

- **Translatable text.** Wrap the 16 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 15.0 KB of code from outside its repository, most of it from phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ContextMenu.Content"] --> c["ContextMenuDemoTransition"]
  p1["ContextMenu.Item"] --> c
  p2["ContextMenu.Portal"] --> c
  p3["ContextMenu.Root"] --> c
  p4["ContextMenu.Separator"] --> c
  p5["ContextMenu.Sub"] --> c
  p6["ContextMenu.SubContent"] --> c
  p7["ContextMenu.SubTrigger"] --> c
  p8["ContextMenu.Trigger"] --> c
  p9["CopySimple"] --> c
  p10["4 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ContextMenuDemoTransition
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ContextMenuDemoTransition: [0.93, 0.50] radius: 8, color: #1a7f37
    BadgeView: [0.37, 0.96]
    ComboboxDemo: [0.37, 0.44]
    ComboboxDemoAutoScrollDelay: [0.37, 0.44]
    ComboboxDemoTransition: [0.37, 0.44]
    DatePickerTitle: [0.37, 0.83]
    DateRangePickerTitle: [0.37, 0.83]
    DropdownMenuDemo: [0.37, 0.50]
    DropdownMenuDemoTransition: [0.37, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BadgeView](../rhodist-pilot-spark-ios/sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 85.4 | Both can appear only sometimes, and have text. | Not found in this one: what it is for. |
| [ComboboxDemo](docs-comboboxdemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text. | Not found in either: what it is for. |
| [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text. | Not found in either: what it is for. |
| [ComboboxDemoTransition](docs-comboboxdemotransition.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text. | Not found in either: what it is for. |
| [DatePickerTitle](../compose-material3/material3-datepickertitle.md) | material3 | Jetpack Compose | 77.3 | Both can appear only sometimes, and have text. | Not found in this one: what it is for. |
| [DateRangePickerTitle](../compose-material3/material3-daterangepickertitle.md) | material3 | Jetpack Compose | 77.6 | Both can appear only sometimes, and have text. | Not found in this one: what it is for. |
| [DropdownMenuDemo](docs-dropdownmenudemo.md) | docs | Svelte | 57.5 | Both can appear only sometimes, and have text. | Not found in either: what it is for. |
| [DropdownMenuDemoTransition](docs-dropdownmenudemotransition.md) | docs | Svelte | 57.5 | Both can appear only sometimes, and have text. | Not found in either: what it is for. |
