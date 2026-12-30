---
name: ProgressTracker.StepLabel
repository: rhodist-pilot/spark-web
source: packages/components/src/progress-tracker/ProgressTrackerStepLabel.tsx
framework: React
written or installed: written
owner: none
score: 76.07
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ProgressTracker.StepLabel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProgressTracker.StepLabel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ProgressTracker.StepLabel"]{1.0000, 0.6667, 0.5625, 0.7400, 0.1667, 1.0000, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["ProgressTracker.StepLabel"] --> u0["A11yProgressTracker"]
```

**Components built on ProgressTracker.StepLabel**

- [A11yProgressTracker](spark-a11yprogresstracker.md)

## Similarity

```mermaid
quadrantChart
    title ProgressTracker.StepLabel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProgressTracker.StepLabel: [0.93, 0.50] radius: 8, color: #1a7f37
    Badge · acme/react: [0.68, 0.10]
    Badge · fixture/feature-react-wrapper: [0.68, 0.66]
    Chip.Content: [0.68, 0.52]
    Chip.LeadingIcon: [0.68, 0.49]
    Chip.TrailingIcon: [0.68, 0.49]
    ChipIcon: [0.68, 0.52]
    Combobox.ItemText: [0.68, 0.53]
    Dropdown.ItemText: [0.68, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Badge · @acme/react](../rhodist-pilot-acme-design-system/acme-react-badge.md) | @acme/react | React | 51.8 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Badge · @fixture/feature-react-wrapper](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badge.md) | @fixture/feature-react-wrapper | React | 85.8 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.Content](spark-ui-components-chip-content.md) | @spark-ui/components | React | 77.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md) | @spark-ui/components | React | 75.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md) | @spark-ui/components | React | 75.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [ChipIcon](spark-ui-components-chipicon.md) | @spark-ui/components | React | 77.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Combobox.ItemText](spark-ui-components-combobox-itemtext.md) | @spark-ui/components | React | 78.0 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Dropdown.ItemText](spark-ui-components-dropdown-itemtext.md) | @spark-ui/components | React | 76.1 | Both are text. Both have text that can show content, and have room for content in text. | — |
