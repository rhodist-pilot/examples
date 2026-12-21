---
name: RatingDisplay.Count
repository: rhodist-pilot/spark-web
source: packages/components/src/rating-display/RatingDisplayCount.tsx
framework: React
written or installed: written
owner: none
score: 77.53
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - translatable text
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RatingDisplay.Count

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RatingDisplay.Count
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["RatingDisplay.Count"]{1.0000, 0.6667, 0.6875, 0.7000, 0.1667, 1.0000, 0.8819, 0.5000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 3.4 KB of code from outside its repository, most of it from class-variance-authority, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["RatingDisplay.Count"] --> u0["A11yRatingDisplay"]
```

**Components built on RatingDisplay.Count**

- [A11yRatingDisplay](spark-a11yratingdisplay.md)

## Similarity

```mermaid
quadrantChart
    title RatingDisplay.Count
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RatingDisplay.Count: [0.93, 0.50] radius: 8, color: #1a7f37
    Divider.Content: [0.72, 0.54]
    RatingDisplay.Value: [0.72, 0.54]
    SelectValue: [0.70, 0.22]
    Checkbox: [0.69, 0.56]
    Code: [0.69, 0.34]
    Dropdown.Value: [0.69, 0.53]
    TableHeaderSelectionCheckbox: [0.69, 0.28]
    TableSelectionCheckbox: [0.69, 0.33]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Divider.Content](spark-ui-components-divider-content.md) | @spark-ui/components | React | 80.1 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
| [RatingDisplay.Value](spark-ui-components-ratingdisplay-value.md) | @spark-ui/components | React | 79.8 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
| [SelectValue](../rhodist-pilot-bits-ui/bits-ui-selectvalue.md) | bits-ui | Svelte | 60.9 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only SelectValue has room for content. |
| [Checkbox](spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
| [Code](../rhodist-pilot-naive-ui/naive-ui-code.md) | naive-ui | Vue | 68.1 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
| [Dropdown.Value](spark-ui-components-dropdown-value.md) | @spark-ui/components | React | 79.3 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
| [TableHeaderSelectionCheckbox](spark-ui-components-tableheaderselectioncheckbox.md) | @spark-ui/components | React | 64.4 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
| [TableSelectionCheckbox](spark-ui-components-tableselectioncheckbox.md) | @spark-ui/components | React | 67.2 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
