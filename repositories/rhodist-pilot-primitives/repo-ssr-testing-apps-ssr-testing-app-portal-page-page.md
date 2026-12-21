---
name: Page
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/portal/page.tsx
framework: React
written or installed: written
owner: none
score: 39.28
findings:
  - border tokens
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few hardcoded values
  - few runtime dependencies
  - no known vulnerabilities
  - state coverage
  - style overrides
  - test existence
  - theme compatibility
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Page

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Page
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Page"]{0.3200, 0.5000, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 0.0000, 0.3750, 1.0000}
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

- **Translatable text.** Wrap the 4 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ConditionalPortal"] --> c["Page"]
  p1["CustomPortalContainer"] --> c
  p2["Portal.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Page: [0.93, 0.50] radius: 8, color: #1a7f37
    ConditionalPortal: [0.57, 0.82]
    ParentOutroTest: [0.53, 0.97]
    TooltipTriggerTeardownTest: [0.53, 0.97]
    AccordionMultiTestControlled: [0.52, 0.97]
    AccordionSingleTestControlled: [0.52, 0.97]
    SparkButton: [0.52, 0.97]
    CodeSyntaxView: [0.50, 0.97]
    CalendarTest: [0.49, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ConditionalPortal](repo-ssr-testing-conditionalportal.md) | @repo/ssr-testing | React | 58.3 | Both can appear only sometimes, have a button that can be pressed, and have text. | Only this one has a heading. Not found in either: what it is for. |
| [ParentOutroTest](../rhodist-pilot-bits-ui/tests-parentoutrotest.md) | tests | Svelte | 75.3 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a heading and text. Not found in this one: what it is for. |
| [TooltipTriggerTeardownTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerteardowntest.md) | tests | Svelte | 73.3 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a heading and text. Not found in this one: what it is for. |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a heading and text. Only AccordionMultiTestControlled can show content. Not found in this one: what it is for. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a heading and text. Only AccordionSingleTestControlled can show content. Not found in this one: what it is for. |
| [SparkButton](../rhodist-pilot-spark-ios/sparkcomponentbutton-sparkbutton.md) | SparkComponentButton | SwiftUI | 77.5 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a heading and text. Only SparkButton has a menu. Not found in either: what it is for. |
| [CodeSyntaxView](../rhodist-pilot-spark-ios/sparkdemo-codesyntaxview.md) | SparkDemo | SwiftUI | 73.3 | Both can appear only sometimes, have a button that can be pressed, and have text. | Only this one has a heading, a button and text. Only CodeSyntaxView has a scrolling area in a list, text in a scrolling area and a scrolling area in a navigation. Not found in this one: what it is for. |
| [CalendarTest](../rhodist-pilot-bits-ui/tests-calendartest.md) | tests | Svelte | 71.6 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a heading, a button and text. Only CalendarTest can show content, and has a button in a main and a main. Not found in this one: what it is for. |
