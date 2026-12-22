---
name: TooltipDemoControlledTriggerId
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demos/tooltip-demo-controlled-trigger-id.svelte
framework: Svelte
written or installed: written
owner: none
score: 62.18
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TooltipDemoControlledTriggerId

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TooltipDemoControlledTriggerId
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["TooltipDemoControlledTriggerId"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.3750, 1.0000}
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

- **Translatable text.** Wrap the 6 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 6.4 KB of code from outside its repository, most of it from phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CursorClick"] --> c["TooltipDemoControlledTriggerId"]
  p1["Tooltip.Content"] --> c
  p2["Tooltip.Portal"] --> c
  p3["Tooltip.Provider"] --> c
  p4["Tooltip.Root"] --> c
  p5["Tooltip.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TooltipDemoControlledTriggerId
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TooltipDemoControlledTriggerId: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonNestedSlottable · repo/ssr-testing: [0.63, 0.37]
    ButtonNestedSlottable · repo/ssr-testing: [0.63, 0.37]
    Banner: [0.61, 0.52]
    CheckboxGroupUIView: [0.58, 0.79]
    PromoBanner: [0.56, 0.43]
    TooltipTriggerDetachTest: [0.56, 0.69]
    AlertDialogTest: [0.53, 0.73]
    CollapsibleHiddenUntilFoundTest: [0.53, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one has text. Not found in this one: what it is for. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one has text. Not found in this one: what it is for. |
| [Banner](../rhodist-pilot-known-components/acmebanner-banner.md) | AcmeBanner | SwiftUI | 63.1 | Both have a button that can be pressed, and have text that can show content. | Only this one has text in a button. Not found in either: what it is for. |
| [CheckboxGroupUIView](../rhodist-pilot-spark-ios/spark-checkboxgroupuiview.md) | Spark | UIKit | 79.6 | Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one has text. Only CheckboxGroupUIView has a scrolling area in a button. Not found in this one: what it is for. |
| [PromoBanner](../rhodist-pilot-acme-storefront/acme-storefront-promobanner.md) | @acme/storefront | Vue | 57.9 | Both have a button that can be pressed, and have text that can show content. | Only this one has text in a button. Only PromoBanner can appear only sometimes. Not found in either: what it is for. |
| [TooltipTriggerDetachTest](tests-tooltiptriggerdetachtest.md) | tests | Svelte | 73.3 | Both have a button that can be pressed, and have text that can show content. | Only this one has text in a button. Only TooltipTriggerDetachTest can appear only sometimes. Not found in this one: what it is for. |
| [AlertDialogTest](tests-alertdialogtest.md) | tests | Svelte | 76.0 | Both have a button that can be pressed, and have text that can show content. | Only this one has text in a button, a button and text. Only AlertDialogTest has text in a main, a button in a main and a main. Not found in this one: what it is for. |
| [CollapsibleHiddenUntilFoundTest](tests-collapsiblehiddenuntilfoundtest.md) | tests | Svelte | 76.5 | Both have a button that can be pressed, and have text that can show content. | Only this one has text in a button, a button and text. Only CollapsibleHiddenUntilFoundTest has text in a main, a button in a main and a main. Not found in this one: what it is for. |
