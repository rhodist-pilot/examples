---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/menu/menu.tsx
framework: React
written or installed: written
owner: none
score: 47.18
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
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["Home"]{1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.8333, 0.3708, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 123 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Debug leftovers.** Remove the debug artifact. Debug output pollutes the console, risks leaking information, and signals unfinished work. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ExampleMenu"] --> c["Home"]
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home: [0.93, 0.50] radius: 8, color: #1a7f37
    ExampleMenu: [0.52, 0.59]
    TooltipDemoControlledTriggerId: [0.49, 0.75]
    ButtonNestedSlottable · repo/ssr-testing: [0.47, 0.62]
    ButtonNestedSlottable · repo/ssr-testing: [0.47, 0.62]
    Banner: [0.47, 0.77]
    CheckboxGroupUIView: [0.46, 0.97]
    SandpackConsole · codesandbox/sandpack-react: [0.45, 0.83]
    SandpackConsole · codesandbox/sandpack-react: [0.45, 0.83]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ExampleMenu](playground-react-examplemenu.md) | playground-react | React | 52.4 | Both have a button that can be pressed, have text that can show content, and have an icon in text and text in a button. | Not found in either: what it is for. |
| [TooltipDemoControlledTriggerId](../rhodist-pilot-bits-ui/docs-tooltipdemocontrolledtriggerid.md) | docs | Svelte | 62.2 | Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one has an icon in text and room for content. Not found in either: what it is for. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one has an icon in text and text. Not found in this one: what it is for. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one has an icon in text and text. Not found in this one: what it is for. |
| [Banner](../rhodist-pilot-known-components/acmebanner-banner.md) | AcmeBanner | SwiftUI | 63.1 | Both have a button that can be pressed, and have text that can show content. | Only this one has an icon in text and text in a button. Not found in either: what it is for. |
| [CheckboxGroupUIView](../rhodist-pilot-spark-ios/spark-checkboxgroupuiview.md) | Spark | UIKit | 79.6 | Both have a button that can be pressed, have text that can show content, and have text in a button. | Only this one has an icon in text and text. Only CheckboxGroupUIView has a scrolling area in a button. Not found in this one: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both have a button that can be pressed, and have text that can show content. | Only this one has an icon that can draw a picture, and has an icon in text and text in a button. Only SandpackConsole · @codesandbox/sandpack-react can appear only sometimes. Not found in either: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both have a button that can be pressed, and have text that can show content. | Only this one has an icon that can draw a picture, and has an icon in text and text in a button. Only SandpackConsole · @codesandbox/sandpack-react can appear only sometimes. Not found in either: what it is for. |
