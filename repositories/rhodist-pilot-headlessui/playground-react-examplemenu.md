---
name: ExampleMenu
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/menu/menu.tsx
framework: React
written or installed: written
owner: none
score: 52.44
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - no debug output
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
rhodist version: source-253f0ffe9790
---

# ExampleMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ExampleMenu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["ExampleMenu"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.8333, 0.3708, 0.2778, 0.3750, 1.0000}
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

#### Internationalization

- **Translatable text.** The component has 13 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Debug leftovers.** The component contains 1 debugging statement left over from development. Remove it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["CustomMenuItem"] --> c["ExampleMenu"]
  p1["Menu"] --> c
  p2["Menu.Button"] --> c
  p3["Menu.Item"] --> c
  p4["Menu.Items"] --> c
  c --> u0["Home · playground-react"]
  c --> u1["Home · playground-react"]
```

**Components built on ExampleMenu**

- [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-home.md)
- [Home · playground-react](playground-react-playgrounds-react-page-examples-popover-popover-home.md)

## Similarity

```mermaid
quadrantChart
    title ExampleMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ExampleMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    Home: [0.52, 0.41]
    TooltipDemoControlledTriggerId: [0.49, 0.66]
    ButtonNestedSlottable · repo/ssr-testing: [0.47, 0.53]
    ButtonNestedSlottable · repo/ssr-testing: [0.47, 0.53]
    Banner: [0.47, 0.68]
    CheckboxGroupUIView: [0.46, 0.95]
    SandpackConsole · codesandbox/sandpack-react: [0.45, 0.75]
    SandpackConsole · codesandbox/sandpack-react: [0.45, 0.75]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home](playground-react-playgrounds-react-page-examples-menu-menu-home.md) | playground-react | React | 47.2 | Both have a button that can be pressed, have text that can show content, and have an icon in text and text in a button. | Not found in either: what it is for. |
| [TooltipDemoControlledTriggerId](../rhodist-pilot-bits-ui/docs-tooltipdemocontrolledtriggerid.md) | docs | Svelte | 62.2 | Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one has an icon in text and room for content. Not found in either: what it is for. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one has an icon in text and text. Not found in this one: what it is for. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one has an icon in text and text. Not found in this one: what it is for. |
| [Banner](../rhodist-pilot-known-components/acmebanner-banner.md) | AcmeBanner | SwiftUI | 63.1 | Both have a button that can be pressed, and have text that can show content. | Only this one has an icon in text and text in a button. Not found in either: what it is for. |
| [CheckboxGroupUIView](../rhodist-pilot-spark-ios/spark-checkboxgroupuiview.md) | Spark | UIKit | 79.6 | Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one has an icon in text and text. Only CheckboxGroupUIView has a scrolling area in a button. Not found in this one: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both have a button that can be pressed, and have text that can show content. | Only this one has an icon that can draw a picture, and has an icon in text and text in a button. Only SandpackConsole · @codesandbox/sandpack-react can appear only sometimes. Not found in either: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both have a button that can be pressed, and have text that can show content. | Only this one has an icon that can draw a picture, and has an icon in text and text in a button. Only SandpackConsole · @codesandbox/sandpack-react can appear only sometimes. Not found in either: what it is for. |
