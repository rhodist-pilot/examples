---
name: Home
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/examples/command/vercel/home.svelte
framework: Svelte
written or installed: written
owner: none
score: 56.98
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - input naming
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

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Home"]{1.0000, 0.6000, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: searchProjects. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 10 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: searchProjects (event). Rename them to match. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Command.Group"] --> c["Home"]
  p1["Command.GroupHeading"] --> c
  p2["Command.GroupItems"] --> c
  p3["ContactIcon"] --> c
  p4["DocsIcon"] --> c
  p5["FeedbackIcon"] --> c
  p6["Item"] --> c
  p7["PlusIcon"] --> c
  p8["ProjectsIcon"] --> c
  p9["TeamsIcon"] --> c
  c --> u0["VercelCommand"]
```

**Components built on Home**

- [VercelCommand](docs-vercelcommand.md)

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home: [0.93, 0.50] radius: 8, color: #1a7f37
    Arrow: [0.38, 0.65]
    FloatingLayerArrow: [0.38, 0.57]
    MenuArrow: [0.38, 0.66]
    PopoverArrow: [0.38, 0.66]
    TooltipArrow: [0.38, 0.66]
    RatingDisplay.Stars: [0.37, 0.78]
    RatingDisplayStar: [0.37, 0.72]
    Callout: [0.36, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Arrow](bits-ui-arrow.md) | bits-ui | Svelte | 66.2 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only this one has an icon. Only Arrow has an icon in text, room for content in text and room for content. Not found in this one: what it is for. |
| [FloatingLayerArrow](bits-ui-floatinglayerarrow.md) | bits-ui | Svelte | 61.3 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only this one has an icon. Only FloatingLayerArrow has an icon in text, room for content in text and room for content. Not found in this one: what it is for. |
| [MenuArrow](bits-ui-menuarrow.md) | bits-ui | Svelte | 66.3 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only this one has an icon. Only MenuArrow has an icon in text, room for content in text and room for content. Not found in this one: what it is for. |
| [PopoverArrow](bits-ui-popoverarrow.md) | bits-ui | Svelte | 66.3 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only this one has an icon. Only PopoverArrow has an icon in text, room for content in text and room for content. Not found in this one: what it is for. |
| [TooltipArrow](bits-ui-tooltiparrow.md) | bits-ui | Svelte | 66.3 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only this one has an icon. Only TooltipArrow has an icon in text, room for content in text and room for content. Not found in this one: what it is for. |
| [RatingDisplay.Stars](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplay-stars.md) | @spark-ui/components | React | 73.5 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only RatingDisplay.Stars has an icon that can show content. Not found in either: what it is for. |
| [RatingDisplayStar](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplaystar.md) | @spark-ui/components | React | 70.5 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only RatingDisplayStar has an icon that can show content. Not found in either: what it is for. |
| [Callout](../rhodist-pilot-spark-web/spark-callout.md) | spark | React | 62.3 | Both can appear only sometimes, have text that can show content, and have an icon that can draw a picture. | Only Callout has an icon that can show content, and has room for content. Not found in either: what it is for. |
