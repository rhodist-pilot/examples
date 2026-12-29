---
name: ButtonNestedSlottable
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/slot/server.tsx
framework: React
written or installed: written
owner: none
score: 54.29
findings:
  - changelog
  - component description
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input documentation
  - no known vulnerabilities
  - required input defaults
  - spacing tokens
  - state coverage
  - test existence
  - theme compatibility
  - translatable text
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - ButtonNestedSlottable · @repo/ssr-testing
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ButtonNestedSlottable

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ButtonNestedSlottable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ButtonNestedSlottable"]{1.0000, 0.2400, 0.6667, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 0.0000, 0.6667, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, asChild. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 3 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 4 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. Update or replace them, critical ones first. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: children, asChild. Add a type to each one. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: children. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Slot.Slottable"] --> c["ButtonNestedSlottable"]
  c --> u0["Page"]
```

**Components built on ButtonNestedSlottable**

- [Page](repo-ssr-testing-apps-ssr-testing-app-slot-page-page.md)

## Similarity

```mermaid
quadrantChart
    title ButtonNestedSlottable
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ButtonNestedSlottable · repo/ssr-testing: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonNestedSlottable · repo/ssr-testing: [0.80, 0.50]
    CheckboxGroupUIView: [0.74, 0.92]
    TooltipTriggerDetachTest: [0.69, 0.82]
    TooltipDemoControlledTriggerId: [0.63, 0.63]
    CheckboxUIView: [0.62, 0.88]
    ClearButton: [0.62, 0.89]
    IconButtonNestedSlottable: [0.61, 0.24]
    ButtonSlottable: [0.60, 0.58]
```

The most similar is ButtonNestedSlottable · @repo/ssr-testing. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonNestedSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both are buttons. Both have a button that can be pressed, have text that can show content, and have text in a button. | — |
| [CheckboxGroupUIView](../rhodist-pilot-spark-ios/spark-checkboxgroupuiview.md) | Spark | UIKit | 79.6 | Both are buttons. Both have a button that can be pressed, have text that can show content, and have text in a button. | Only CheckboxGroupUIView has a scrolling area in a button. |
| [TooltipTriggerDetachTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerdetachtest.md) | tests | Svelte | 73.3 | Both are buttons. Both have a button that can be pressed, and have text that can show content. | Only this one has text in a button. Only TooltipTriggerDetachTest can appear only sometimes, and has text. |
| [TooltipDemoControlledTriggerId](../rhodist-pilot-bits-ui/docs-tooltipdemocontrolledtriggerid.md) | docs | Svelte | 62.2 | Both have a button that can be pressed, have text that can show content, and have text in a button. | Only TooltipDemoControlledTriggerId has text. Not found in TooltipDemoControlledTriggerId: what it is for. |
| [CheckboxUIView](../rhodist-pilot-spark-ios/spark-checkboxuiview.md) | Spark | UIKit | 77.0 | Both are buttons. Both have a button that can be pressed, and have text in a button. | Only this one has text that can show content. |
| [ClearButton](../rhodist-pilot-spark-ios/sparkcomponentformfield-clearbutton.md) | SparkComponentFormField | SwiftUI | 77.7 | Both are buttons. Both have a button that can be pressed, and have text in a button. | Only this one has text that can show content. |
| [IconButtonNestedSlottable](repo-ssr-testing-apps-ssr-testing-app-slot-server-iconbuttonnestedslottable.md) | @repo/ssr-testing | React | 38.8 | Both are buttons. Both have a button that can be pressed, and have text that can show content. | Only this one has text in a button. Only IconButtonNestedSlottable has a button that can show content, and has text. |
| [ButtonSlottable](repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonslottable.md) | @repo/ssr-testing | React | 58.9 | Both are buttons. Both can show content, have a button that can be pressed, and have text in a button. | Only this one has text that can show content. Only ButtonSlottable has room for content in a button. |
