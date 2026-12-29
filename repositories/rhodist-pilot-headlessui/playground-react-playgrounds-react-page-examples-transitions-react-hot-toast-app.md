---
name: App
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/transitions/react-hot-toast.tsx
framework: React
written or installed: written
owner: none
score: 54.86
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - no known vulnerabilities
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# App

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title App
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["App"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.5000, 0.3750, 1.0000}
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

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["TailwindToaster"] --> c["App"]
  p1["Toaster"] --> c
  p2["ToastIcon"] --> c
  p3["Transition"] --> c
```

## Similarity

```mermaid
quadrantChart
    title App
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    App: [0.93, 0.50] radius: 8, color: #1a7f37
    PromoBanner: [0.45, 0.55]
    TooltipTriggerDetachTest: [0.45, 0.81]
    SandpackConsole · codesandbox/sandpack-react: [0.43, 0.71]
    SandpackConsole · codesandbox/sandpack-react: [0.43, 0.71]
    Banner: [0.41, 0.64]
    TooltipDemoControlledTriggerId: [0.39, 0.62]
    NzSubMenuTitle: [0.38, 0.78]
    AccordionHiddenUntilFoundTest: [0.38, 0.88]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PromoBanner](../rhodist-pilot-acme-storefront/acme-storefront-promobanner.md) | @acme/storefront | Vue | 57.9 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one can react to hover, and has room for content. Not found in either: what it is for. |
| [TooltipTriggerDetachTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerdetachtest.md) | tests | Svelte | 73.3 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one can react to hover, and has room for content. Not found in this one: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one can react to hover. Not found in either: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one can react to hover. Not found in either: what it is for. |
| [Banner](../rhodist-pilot-known-components/acmebanner-banner.md) | AcmeBanner | SwiftUI | 63.1 | Both have a button that can be pressed, and have text that can show content. | Only this one can react to hover and appear only sometimes, and has room for content. Not found in either: what it is for. |
| [TooltipDemoControlledTriggerId](../rhodist-pilot-bits-ui/docs-tooltipdemocontrolledtriggerid.md) | docs | Svelte | 62.2 | Both have a button that can be pressed, and have text that can show content. | Only this one can react to hover and appear only sometimes, and has room for content. Only TooltipDemoControlledTriggerId has text in a button. Not found in either: what it is for. |
| [NzSubMenuTitle](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsubmenutitle.md) | ng-zorro-antd | Angular | 71.7 | Both can react to hover, be pressed and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [AccordionHiddenUntilFoundTest](../rhodist-pilot-bits-ui/tests-accordionhiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one can react to hover, and has a button and text. Only AccordionHiddenUntilFoundTest has text in a main and a button in a main. Not found in this one: what it is for. |
