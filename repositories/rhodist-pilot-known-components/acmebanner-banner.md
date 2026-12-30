---
name: Banner
repository: rhodist-pilot/known-components
source: feature-swiftui-strings/Sources/AcmeBanner/Banner.swift
framework: SwiftUI
written or installed: written
owner: none
score: 63.14
findings:
  - changelog
  - composed content
  - edge case coverage
  - few hardcoded values
  - input documentation
  - spacing tokens
  - state coverage
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: unknown
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Banner

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Banner
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Banner"]{1.0000, 0.2743, 1.0000, 0.2143, 0.0000, 1.0000, 1.0000, 1.0000, 0.4445, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Input documentation.** Undocumented inputs: message. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Banner
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Banner: [0.93, 0.50] radius: 8, color: #1a7f37
    TooltipDemoControlledTriggerId: [0.61, 0.48]
    PromoBanner: [0.59, 0.41]
    TooltipTriggerDetachTest: [0.59, 0.67]
    ButtonNestedSlottable · repo/ssr-testing: [0.59, 0.35]
    ButtonNestedSlottable · repo/ssr-testing: [0.59, 0.35]
    CheckboxGroupUIView: [0.56, 0.77]
    SandpackConsole · codesandbox/sandpack-react: [0.54, 0.57]
    SandpackConsole · codesandbox/sandpack-react: [0.54, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TooltipDemoControlledTriggerId](../rhodist-pilot-bits-ui/docs-tooltipdemocontrolledtriggerid.md) | docs | Svelte | 62.2 | Both have a button that can be pressed, and have text that can show content. | Only TooltipDemoControlledTriggerId has text in a button. Not found in either: what it is for. |
| [PromoBanner](../rhodist-pilot-acme-storefront/acme-storefront-promobanner.md) | @acme/storefront | Vue | 57.9 | Both have a button that can be pressed, and have text that can show content. | Only PromoBanner can appear only sometimes. Not found in either: what it is for. |
| [TooltipTriggerDetachTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerdetachtest.md) | tests | Svelte | 73.3 | Both have a button that can be pressed, and have text that can show content. | Only TooltipTriggerDetachTest can appear only sometimes. Not found in this one: what it is for. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both have a button that can be pressed, and have text that can show content. | Only this one has text. Only ButtonNestedSlottable · @repo/ssr-testing has text in a button. Not found in this one: what it is for. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both have a button that can be pressed, and have text that can show content. | Only this one has text. Only ButtonNestedSlottable · @repo/ssr-testing has text in a button. Not found in this one: what it is for. |
| [CheckboxGroupUIView](../rhodist-pilot-spark-ios/spark-checkboxgroupuiview.md) | Spark | UIKit | 79.6 | Both have a button that can be pressed, and have text that can show content. | Only this one has text. Only CheckboxGroupUIView has a scrolling area in a button and text in a button. Not found in this one: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both have a button that can be pressed, and have text that can show content. | Only SandpackConsole · @codesandbox/sandpack-react can appear only sometimes. Not found in either: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both have a button that can be pressed, and have text that can show content. | Only SandpackConsole · @codesandbox/sandpack-react can appear only sometimes. Not found in either: what it is for. |
