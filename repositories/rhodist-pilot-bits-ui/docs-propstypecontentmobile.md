---
name: PropsTypeContentMobile
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/api-ref/props/props-type-content-mobile.svelte
framework: Svelte
written or installed: written
owner: none
score: 56.27
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
  - input documentation
  - no raw markup
  - required input defaults
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# PropsTypeContentMobile

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PropsTypeContentMobile
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PropsTypeContentMobile"]{1.0000, 0.7500, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.0000, 0.3750, 0.8261}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prop. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: prop. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Security

- **Unsafe HTML.** The component displays HTML without cleaning it first, which could let an attacker add their own. Show plain text instead, or clean the HTML with a trusted sanitizer. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 109.9 KB of code from outside its repository, mostly from tailwind-merge, phosphor-svelte, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Code"] --> c["PropsTypeContentMobile"]
  p1["Info"] --> c
  p2["Popover.Root"] --> c
  p3["Popover.Trigger"] --> c
  p4["PopoverContent"] --> c
  p5["PropsBindableBadge"] --> c
  p6["PropsRequiredBadge"] --> c
  p7["ScrollArea"] --> c
  p8["Separator.Root"] --> c
  c --> u0["PropsTable"]
```

**Components built on PropsTypeContentMobile**

- [PropsTable](docs-propstable.md)

## Similarity

```mermaid
quadrantChart
    title PropsTypeContentMobile
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PropsTypeContentMobile: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorIndicator: [0.57, 0.63]
    DataAttrsValueContentMobile: [0.57, 0.56]
    Divider.Content: [0.57, 0.90]
    RatingDisplay.Count: [0.57, 0.85]
    RatingDisplay.Value: [0.57, 0.89]
    Select.Value: [0.57, 0.92]
    AvatarFallback: [0.54, 0.57]
    CheckboxGroupLabel: [0.54, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorIndicator](../rhodist-pilot-naive-ui/naive-ui-colorindicator.md) | naive-ui | Vue | 64.0 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [DataAttrsValueContentMobile](docs-dataattrsvaluecontentmobile.md) | docs | Svelte | 59.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Divider.Content](../rhodist-pilot-spark-web/spark-ui-components-divider-content.md) | @spark-ui/components | React | 80.1 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [RatingDisplay.Count](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplay-count.md) | @spark-ui/components | React | 77.5 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [RatingDisplay.Value](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplay-value.md) | @spark-ui/components | React | 79.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [Select.Value](../rhodist-pilot-spark-web/spark-ui-components-select-value.md) | @spark-ui/components | React | 81.7 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [AvatarFallback](bits-ui-avatarfallback.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only AvatarFallback has room for content. Not found in either: what it is for. |
| [CheckboxGroupLabel](bits-ui-checkboxgrouplabel.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only CheckboxGroupLabel has room for content. Not found in either: what it is for. |
