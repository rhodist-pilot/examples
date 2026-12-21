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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: searchProjects. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 10 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: searchProjects (event). _Effort: large._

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
