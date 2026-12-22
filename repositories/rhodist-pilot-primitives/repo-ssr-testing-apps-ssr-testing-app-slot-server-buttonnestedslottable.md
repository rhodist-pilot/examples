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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, asChild. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 3 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (4 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: children, asChild. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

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
