---
name: ConditionalPortal
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/portal/conditional-portal.tsx
framework: React
written or installed: written
owner: none
score: 58.33
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - no known vulnerabilities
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

# ConditionalPortal

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ConditionalPortal
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["ConditionalPortal"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. Update or replace them, critical ones first. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Portal.Root"] --> c["ConditionalPortal"]
  c --> u0["Page"]
```

**Components built on ConditionalPortal**

- [Page](repo-ssr-testing-apps-ssr-testing-app-portal-page-page.md)

## Similarity

```mermaid
quadrantChart
    title ConditionalPortal
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ConditionalPortal: [0.93, 0.50] radius: 8, color: #1a7f37
    Page: [0.57, 0.18]
    ParentOutroTest: [0.56, 0.78]
    TooltipTriggerTeardownTest: [0.56, 0.75]
    AccordionMultiTestControlled: [0.55, 0.82]
    AccordionSingleTestControlled: [0.55, 0.78]
    SparkButton: [0.53, 0.82]
    CodeSyntaxView: [0.50, 0.75]
    CalendarTest: [0.50, 0.72]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Page](repo-ssr-testing-apps-ssr-testing-app-portal-page-page.md) | @repo/ssr-testing | React | 39.3 | Both can appear only sometimes, have a button that can be pressed, and have text. | Only Page has a heading. Not found in either: what it is for. |
| [ParentOutroTest](../rhodist-pilot-bits-ui/tests-parentoutrotest.md) | tests | Svelte | 75.3 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has text. Not found in this one: what it is for. |
| [TooltipTriggerTeardownTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerteardowntest.md) | tests | Svelte | 73.3 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has text. Not found in this one: what it is for. |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has text. Only AccordionMultiTestControlled can show content. Not found in this one: what it is for. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has text. Only AccordionSingleTestControlled can show content. Not found in this one: what it is for. |
| [SparkButton](../rhodist-pilot-spark-ios/sparkcomponentbutton-sparkbutton.md) | SparkComponentButton | SwiftUI | 77.5 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has text. Only SparkButton has a menu. Not found in either: what it is for. |
| [CodeSyntaxView](../rhodist-pilot-spark-ios/sparkdemo-codesyntaxview.md) | SparkDemo | SwiftUI | 73.3 | Both can appear only sometimes, have a button that can be pressed, and have text. | Only this one has a button and text. Only CodeSyntaxView has a scrolling area in a list, text in a scrolling area and a scrolling area in a navigation. Not found in this one: what it is for. |
| [CalendarTest](../rhodist-pilot-bits-ui/tests-calendartest.md) | tests | Svelte | 71.6 | Both can appear only sometimes, and have a button that can be pressed. | Only this one has a button and text. Only CalendarTest can show content, and has a button in a main and a main. Not found in this one: what it is for. |
