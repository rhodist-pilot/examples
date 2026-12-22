---
name: RatingGroupDemoRtl
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/rating-group-demo-rtl.svelte
framework: Svelte
written or installed: written
owner: none
score: 54.12
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - import hygiene
  - pluralization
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

# RatingGroupDemoRtl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RatingGroupDemoRtl
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RatingGroupDemoRtl"]{1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 3 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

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

- **Dependency weight.** The component delivers 12.2 KB of code from outside its repository, most of it from phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RatingGroup.Item"] --> c["RatingGroupDemoRtl"]
  p1["RatingGroup.Root"] --> c
  p2["Star"] --> c
  p3["StarHalf"] --> c
```

## Similarity

```mermaid
quadrantChart
    title RatingGroupDemoRtl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RatingGroupDemoRtl: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingGroupDemoNoHover: [0.58, 0.50]
    NzCountdown: [0.50, 0.81]
    NzStatistic: [0.50, 0.77]
    Card: [0.49, 0.97]
    NzCard: [0.49, 0.79]
    AccordionDemo: [0.49, 0.50]
    AvatarFallback: [0.49, 0.81]
    BackgroundColorPreview: [0.49, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RatingGroupDemoNoHover](docs-ratinggroupdemonohover.md) | docs | Svelte | 54.1 | Both can appear only sometimes, have text that can show content, and have a heading. | Not found in either: what it is for. |
| [NzCountdown](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcountdown.md) | ng-zorro-antd | Angular | 72.5 | Both can appear only sometimes, have text that can show content, and have a heading. | Only NzCountdown has a list item in a list, a list and room for content. Not found in either: what it is for. |
| [NzStatistic](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzstatistic.md) | ng-zorro-antd | Angular | 70.5 | Both can appear only sometimes, have text that can show content, and have a heading. | Only NzStatistic has a list item in a list, a list and room for content. Not found in either: what it is for. |
| [Card](../rhodist-pilot-ant-design/antd-card.md) | antd | React | 84.0 | Both can appear only sometimes, have text that can show content, and have a heading. | Only Card has text in a list item, a list item in a list and a list. Not found in either: what it is for. |
| [NzCard](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcard.md) | ng-zorro-antd | Angular | 71.5 | Both can appear only sometimes, have text that can show content, and have a heading. | Only NzCard has text in a list item, a list item in a list and a list. Not found in either: what it is for. |
| [AccordionDemo](docs-accordiondemo.md) | docs | Svelte | 54.1 | Both can appear only sometimes, and have text that can show content. | Only this one has a heading. Not found in either: what it is for. |
| [AvatarFallback](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 72.5 | Both can appear only sometimes, and have text that can show content. | Only this one has a heading. Not found in this one: what it is for. |
| [BackgroundColorPreview](../rhodist-pilot-spark-web/spark-backgroundcolorpreview.md) | spark | React | 49.4 | Both can appear only sometimes, and have text that can show content. | Only this one has a heading. Not found in either: what it is for. |
