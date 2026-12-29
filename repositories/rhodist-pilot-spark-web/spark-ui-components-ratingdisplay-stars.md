---
name: RatingDisplay.Stars
repository: rhodist-pilot/spark-web
source: packages/components/src/rating-display/RatingDisplayStars.tsx
framework: React
written or installed: written
owner: none
score: 73.55
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - pluralization
  - small dependency tree
  - style overrides
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RatingDisplay.Stars

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RatingDisplay.Stars
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["RatingDisplay.Stars"]{1.0000, 0.6667, 0.7292, 0.7000, 0.1667, 1.0000, 0.8819, 0.0000, 0.5000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: size. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RatingDisplayStar"] --> c["RatingDisplay.Stars"]
  c --> u0["A11yRatingDisplay"]
```

**Components built on RatingDisplay.Stars**

- [A11yRatingDisplay](spark-a11yratingdisplay.md)

## Similarity

```mermaid
quadrantChart
    title RatingDisplay.Stars
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RatingDisplay.Stars: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingDisplayStar: [0.59, 0.45]
    Callout: [0.56, 0.31]
    FormField.StateMessage: [0.56, 0.55]
    Select.Trigger: [0.55, 0.55]
    Combobox.ItemIndicator: [0.51, 0.62]
    Dropdown.ItemIndicator: [0.51, 0.61]
    A11yReport: [0.50, 0.15]
    A11yRatingDisplay: [0.48, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RatingDisplayStar](spark-ui-components-ratingdisplaystar.md) | @spark-ui/components | React | 70.5 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Not found in either: what it is for. |
| [Callout](spark-callout.md) | spark | React | 62.3 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only Callout has room for content. Not found in either: what it is for. |
| [FormField.StateMessage](spark-ui-components-formfield-statemessage.md) | @spark-ui/components | React | 76.7 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only FormField.StateMessage has room for content. Not found in this one: what it is for. |
| [Select.Trigger](spark-ui-components-select-trigger.md) | @spark-ui/components | React | 76.7 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only Select.Trigger has room for content in text. Not found in either: what it is for. |
| [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md) | @spark-ui/components | React | 80.8 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only this one has an icon. Only Combobox.ItemIndicator has an icon in text and room for content in text. Not found in this one: what it is for. |
| [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md) | @spark-ui/components | React | 80.4 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only this one has an icon. Only Dropdown.ItemIndicator has an icon in text and room for content in text. Not found in this one: what it is for. |
| [A11yReport](spark-a11yreport.md) | spark | React | 52.5 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only A11yReport has text in a list item, a list item in a list and a list. Not found in either: what it is for. |
| [A11yRatingDisplay](spark-a11yratingdisplay.md) | spark | React | 62.5 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only this one has text and an icon. Only A11yRatingDisplay has an icon in a region, room for content in a region and text in a region. Not found in this one: what it is for. |
