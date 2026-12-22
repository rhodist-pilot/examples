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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, children, kind. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
