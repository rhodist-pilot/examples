---
name: Pallete
repository: rhodist-pilot/naive-ui
source: src/color-picker/src/Pallete.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 63.74
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - ssr compatibility
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Pallete

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Pallete
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Pallete"]{1.0000, 0.7778, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.6667, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: clsPrefix, rgba, displayedHue, displayedSv, onUpdateSV, onComplete. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 12.7 KB of code from outside its repository, mostly from evtd. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: displayedSv, onUpdateSV. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: rgba, displayedSv, onUpdateSV, onComplete. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Pallete
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Pallete: [0.93, 0.50] radius: 8, color: #1a7f37
    CodeSyntaxView: [0.30, 0.66]
    ConditionalPortal: [0.30, 0.41]
    Page: [0.30, 0.09]
    ParentOutroTest: [0.30, 0.69]
    SparkButton: [0.30, 0.73]
    TooltipTriggerTeardownTest: [0.30, 0.66]
    AccordionMultiTestControlled: [0.30, 0.73]
    AccordionSingleTestControlled: [0.30, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CodeSyntaxView](../rhodist-pilot-spark-ios/sparkdemo-codesyntaxview.md) | SparkDemo | SwiftUI | 73.3 | Both can be pressed and appear only sometimes. | Only CodeSyntaxView has a scrolling area in a list, text in a scrolling area and a scrolling area in a navigation. Not found in this one: what it is for. |
| [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) | @repo/ssr-testing | React | 58.3 | Both can be pressed and appear only sometimes. | Not found in either: what it is for. |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-portal-page-page.md) | @repo/ssr-testing | React | 39.3 | Both can be pressed and appear only sometimes. | Not found in either: what it is for. |
| [ParentOutroTest](../rhodist-pilot-bits-ui/tests-parentoutrotest.md) | tests | Svelte | 75.3 | Both can be pressed and appear only sometimes. | Not found in this one: what it is for. |
| [SparkButton](../rhodist-pilot-spark-ios/sparkcomponentbutton-sparkbutton.md) | SparkComponentButton | SwiftUI | 77.5 | Both can be pressed and appear only sometimes. | Not found in either: what it is for. |
| [TooltipTriggerTeardownTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerteardowntest.md) | tests | Svelte | 73.3 | Both can be pressed and appear only sometimes. | Not found in this one: what it is for. |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both can be pressed and appear only sometimes. | Only AccordionMultiTestControlled can show content. Not found in this one: what it is for. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both can be pressed and appear only sometimes. | Only AccordionSingleTestControlled can show content. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
