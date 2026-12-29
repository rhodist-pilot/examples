---
name: Callout
repository: rhodist-pilot/spark-web
source: documentation/helpers/Callout/index.tsx
framework: React
written or installed: written
owner: none
score: 62.34
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - license compatibility
  - null tolerance
  - simple functions
  - small dependency tree
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Callout

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Callout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Callout"]{1.0000, 0.7500, 0.0714, 0.0000, 0.4286, 0.8917, 0.6486, 1.0000, 0.6667, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: title, children, kind. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AlertOutline"] --> c["Callout"]
  p1["Check"] --> c
  p2["Icon"] --> c
  p3["IdeaOutline"] --> c
  p4["InfoOutline"] --> c
  p5["WarningOutline"] --> c
  c --> u0["A11yReport"]
```

**Components built on Callout**

- [A11yReport](spark-a11yreport.md)

## Similarity

```mermaid
quadrantChart
    title Callout
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Callout: [0.93, 0.50] radius: 8, color: #1a7f37
    FormField.StateMessage: [0.60, 0.74]
    RatingDisplay.Stars: [0.56, 0.69]
    RatingDisplayStar: [0.56, 0.64]
    Select.Trigger: [0.54, 0.74]
    Combobox.ItemIndicator: [0.51, 0.81]
    Dropdown.ItemIndicator: [0.51, 0.80]
    A11yReport: [0.50, 0.34]
    Arrow: [0.49, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FormField.StateMessage](spark-ui-components-formfield-statemessage.md) | @spark-ui/components | React | 76.7 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in this one: what it is for. |
| [RatingDisplay.Stars](spark-ui-components-ratingdisplay-stars.md) | @spark-ui/components | React | 73.5 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only this one has room for content. Not found in either: what it is for. |
| [RatingDisplayStar](spark-ui-components-ratingdisplaystar.md) | @spark-ui/components | React | 70.5 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only this one has room for content. Not found in either: what it is for. |
| [Select.Trigger](spark-ui-components-select-trigger.md) | @spark-ui/components | React | 76.7 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only this one has room for content. Only Select.Trigger has room for content in text. Not found in either: what it is for. |
| [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md) | @spark-ui/components | React | 80.8 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only this one has room for content and an icon. Only Combobox.ItemIndicator has an icon in text and room for content in text. Not found in this one: what it is for. |
| [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md) | @spark-ui/components | React | 80.4 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only this one has room for content and an icon. Only Dropdown.ItemIndicator has an icon in text and room for content in text. Not found in this one: what it is for. |
| [A11yReport](spark-a11yreport.md) | spark | React | 52.5 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only this one has room for content. Only A11yReport has text in a list item, a list item in a list and a list. Not found in either: what it is for. |
| [Arrow](../rhodist-pilot-bits-ui/bits-ui-arrow.md) | bits-ui | Svelte | 66.2 | Both can appear only sometimes, have text that can show content, and have room for content. | Only this one has an icon that can show content. Only Arrow has an icon in text and room for content in text. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
