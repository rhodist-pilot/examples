---
name: TooltipTriggerDetachTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/tooltip/tooltip-trigger-detach-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 73.34
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - state coverage
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TooltipTriggerDetachTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TooltipTriggerDetachTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["TooltipTriggerDetachTest"]{1.0000, 1.0000, 0.5000, 0.0000, 0.8000, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 7 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Tooltip.Content"] --> c["TooltipTriggerDetachTest"]
  p1["Tooltip.Portal"] --> c
  p2["Tooltip.Provider"] --> c
  p3["Tooltip.Root"] --> c
  p4["Tooltip.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TooltipTriggerDetachTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TooltipTriggerDetachTest: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonNestedSlottable · repo/ssr-testing: [0.69, 0.18]
    ButtonNestedSlottable · repo/ssr-testing: [0.69, 0.18]
    PromoBanner: [0.66, 0.24]
    CheckboxGroupUIView: [0.66, 0.60]
    IconButtonNestedSlottable: [0.63, 0.03]
    SandpackConsole · codesandbox/sandpack-react: [0.61, 0.40]
    SandpackConsole · codesandbox/sandpack-react: [0.61, 0.40]
    AccordionMultiTestControlled: [0.60, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both are buttons. Both have a button that can be pressed, and have text that can show content. | Only this one can appear only sometimes, and has text. Only ButtonNestedSlottable · @repo/ssr-testing has text in a button. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both are buttons. Both have a button that can be pressed, and have text that can show content. | Only this one can appear only sometimes, and has text. Only ButtonNestedSlottable · @repo/ssr-testing has text in a button. |
| [PromoBanner](../rhodist-pilot-acme-storefront/acme-storefront-promobanner.md) | @acme/storefront | Vue | 57.9 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Not found in PromoBanner: what it is for. |
| [CheckboxGroupUIView](../rhodist-pilot-spark-ios/spark-checkboxgroupuiview.md) | Spark | UIKit | 79.6 | Both are buttons. Both have a button that can be pressed, and have text that can show content. | Only this one can appear only sometimes, and has text. Only CheckboxGroupUIView has a scrolling area in a button and text in a button. |
| [IconButtonNestedSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-iconbuttonnestedslottable.md) | @repo/ssr-testing | React | 38.8 | Both are buttons. Both have a button that can be pressed, and have text that can show content. | Only this one can appear only sometimes. Only IconButtonNestedSlottable has a button that can show content. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Not found in SandpackConsole · @codesandbox/sandpack-react: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Not found in SandpackConsole · @codesandbox/sandpack-react: what it is for. |
| [AccordionMultiTestControlled](tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both are buttons. Both can appear only sometimes and show content, and have a button that can be pressed. | Only this one has text that can show content. |
