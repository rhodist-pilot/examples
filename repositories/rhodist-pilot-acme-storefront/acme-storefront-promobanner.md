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
rhodist version: source-104857db1256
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

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 9 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: dismissible. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Security

- **Unsafe HTML.** The component displays HTML without cleaning it first, which could let an attacker add their own. Show plain text instead, or clean the HTML with a trusted sanitizer. _Effort: medium._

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
