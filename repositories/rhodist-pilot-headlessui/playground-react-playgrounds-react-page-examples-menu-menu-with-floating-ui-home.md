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
rhodist version: source-253f0ffe9790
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

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 8 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 39.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `menu-with-floating-ui.tsx:90`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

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
