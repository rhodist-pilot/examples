---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/menu/menu-with-floating-ui.tsx
framework: React
written or installed: written
owner: none
score: 50.65
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - no known vulnerabilities
  - small dependency tree
  - ssr compatibility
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

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Home"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.0000, 0.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 8 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 39171 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 123 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `menu-with-floating-ui.tsx:90`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Menu"] --> c["Home"]
  p1["Menu.Button"] --> c
  p2["Menu.Item"] --> c
  p3["Menu.Items"] --> c
  p4["Portal"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.63, 0.50]
    Home · playground-react: [0.53, 0.53]
    Home · playground-react: [0.53, 0.51]
    Home · playground-react: [0.40, 0.53]
    Home · playground-react: [0.32, 0.49]
    Home · playground-react: [0.31, 0.50]
    Breadcrumb.CurrentPage: [0.29, 0.96]
    App: [0.27, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-popper-home.md) | playground-react | React | 50.6 | Both can appear elsewhere on the page, and have a link that can be disabled and go somewhere. | Not found in either: what it is for. |
| [Home · playground-react](playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) | playground-react | React | 52.7 | Both have a link that can be disabled and go somewhere, and have an icon in text. | Only this one can appear elsewhere on the page and appear only sometimes. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) | playground-react | React | 51.2 | Both have a link that can be disabled and go somewhere, and have an icon in text. | Only this one can appear elsewhere on the page and appear only sometimes. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-multiple-elements-home.md) | playground-react | React | 52.3 | Both have a link that can be disabled and go somewhere, and have an icon in text. | Only this one can appear elsewhere on the page and appear only sometimes. Only Home · playground-react has a text field that can show a hint. Not found in this one: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) | playground-react | React | 50.3 | Both can appear only sometimes, have a link that can go somewhere, and have an icon in text. | Only this one can appear elsewhere on the page, and has a link that can be disabled. Only Home · playground-react has a link that can show content. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-dialog-dialog-home.md) | playground-react | React | 50.5 | Both can appear elsewhere on the page, and have a link that can be disabled and go somewhere. | Only this one has an icon in text. Only Home · playground-react has a button that can react to focus and show content, and has text that can be hidden. Not found in either: what it is for. |
| [Breadcrumb.CurrentPage](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-currentpage.md) | @spark-ui/components | React | 78.4 | Both can show content, and have a link that can be disabled and go somewhere. | Only this one can appear elsewhere on the page and appear only sometimes, and has an icon in text. Only Breadcrumb.CurrentPage has a link that can mark the current item and show content, and has room for content in a link. Not found in this one: what it is for. |
| [App](playground-react-playgrounds-react-page-examples-dialog-dialog-scroll-issue-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page and appear only sometimes, and have a link that can go somewhere. | Only this one has a link that can be disabled, and has an icon in text. Only App has a link that can be pressed, and has a button that can react to focus and be pressed. Not found in either: what it is for. |
