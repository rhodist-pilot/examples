---
name: PromoBanner
repository: rhodist-pilot/acme-storefront
source: src/components/PromoBanner.vue
framework: Vue
written or installed: written
owner: none
score: 57.87
findings:
  - accessibility tests
  - border tokens
  - changelog
  - color tokens
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - input defaults
  - input documentation
  - interaction tests
  - no raw markup
  - null tolerance
  - spacing tokens
  - state coverage
  - text overflow handling
  - theme compatibility
  - translatable text
  - typography tokens
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# PromoBanner

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PromoBanner
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["PromoBanner"]{1.0000, 0.0800, 0.8000, 0.1429, 0.3077, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.7500, 0.8261}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Typography tokens.** Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (9 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: dismissible. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Security

- **Raw markup.** Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title PromoBanner
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PromoBanner: [0.93, 0.50] radius: 8, color: #1a7f37
    TooltipTriggerDetachTest: [0.66, 0.76]
    SandpackConsole · codesandbox/sandpack-react: [0.61, 0.66]
    SandpackConsole · codesandbox/sandpack-react: [0.61, 0.66]
    Banner: [0.59, 0.59]
    TooltipDemoControlledTriggerId: [0.56, 0.57]
    AccordionHiddenUntilFoundTest: [0.55, 0.83]
    AccordionMultiHiddenUntilFoundTest: [0.55, 0.83]
    AlertDialogForceMountTest: [0.55, 0.80]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TooltipTriggerDetachTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerdetachtest.md) | tests | Svelte | 73.3 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Not found in this one: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Not found in either: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Not found in either: what it is for. |
| [Banner](../rhodist-pilot-known-components/acmebanner-banner.md) | AcmeBanner | SwiftUI | 63.1 | Both have a button that can be pressed, and have text that can show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [TooltipDemoControlledTriggerId](../rhodist-pilot-bits-ui/docs-tooltipdemocontrolledtriggerid.md) | docs | Svelte | 62.2 | Both have a button that can be pressed, and have text that can show content. | Only this one can appear only sometimes. Only TooltipDemoControlledTriggerId has text in a button. Not found in either: what it is for. |
| [AccordionHiddenUntilFoundTest](../rhodist-pilot-bits-ui/tests-accordionhiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one has a button and text. Only AccordionHiddenUntilFoundTest has text in a main, a button in a main and a main. Not found in this one: what it is for. |
| [AccordionMultiHiddenUntilFoundTest](../rhodist-pilot-bits-ui/tests-accordionmultihiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one has a button and text. Only AccordionMultiHiddenUntilFoundTest has text in a main, a button in a main and a main. Not found in this one: what it is for. |
| [AlertDialogForceMountTest](../rhodist-pilot-bits-ui/tests-alertdialogforcemounttest.md) | tests | Svelte | 76.0 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one has a button and text. Only AlertDialogForceMountTest has text in a main, a button in a main and a main. Not found in this one: what it is for. |
