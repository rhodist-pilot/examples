---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/dialog/dialog.tsx
framework: React
written or installed: written
owner: none
score: 50.51
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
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

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Home"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.7500, 0.3708, 0.0000, 0.3750, 1.0000}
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

#### Internationalization

- **Translatable text.** The component has 19 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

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

#### Code Quality

- **Debug leftovers.** The component contains 13 debugging statements left over from development. Remove it. _Effort: small._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `dialog.tsx:54`: Cannot call impure function during render
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["Home"]
  p1["Dialog"] --> c
  p2["Dialog.Panel"] --> c
  p3["Dialog.Title"] --> c
  p4["Flatpickr"] --> c
  p5["Menu"] --> c
  p6["Menu.Button"] --> c
  p7["Menu.Item"] --> c
  p8["Menu.Items"] --> c
  p9["Nested"] --> c
  p10["3 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.41, 0.42]
    App: [0.37, 0.54]
    Home · playground-react: [0.34, 0.54]
    DialogFocusIssue: [0.32, 0.54]
    Home · playground-react: [0.31, 0.50]
    Home · playground-react: [0.31, 0.50]
    Example: [0.30, 0.48]
    Input.Search: [0.29, 0.93]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home · playground-react](playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) | playground-react | React | 45.5 | Both can appear elsewhere on the page, have a button that can react to focus, have text that can be hidden, and have an icon that can be hidden. | Only this one has a link that can be disabled and go somewhere, and has a button that can show content. Not found in this one: what it is for. |
| [App](playground-react-playgrounds-react-page-examples-dialog-dialog-scroll-issue-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, have a button that can react to focus and be pressed, and have a link that can go somewhere. | Only this one has a link that can be disabled, has text that can be hidden, and has a button that can show content. Only App has a link that can be pressed. Not found in either: what it is for. |
| [Home · playground-react](playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, and have a button that can react to focus, show content and be pressed. | Only this one has a link that can be disabled and go somewhere, and has text that can be hidden. Not found in either: what it is for. |
| [DialogFocusIssue](playground-react-dialogfocusissue.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, and have a button that can react to focus, show content and be pressed. | Only this one has a link that can be disabled and go somewhere, and has text that can be hidden. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-floating-ui-home.md) | playground-react | React | 50.6 | Both can appear elsewhere on the page, and have a link that can be disabled and go somewhere. | Only this one has a button that can react to focus and show content, and has text that can be hidden. Only Home · playground-react has an icon in text. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-popper-home.md) | playground-react | React | 50.6 | Both can appear elsewhere on the page, and have a link that can be disabled and go somewhere. | Only this one has a button that can react to focus and show content, and has text that can be hidden. Only Home · playground-react has an icon in text. Not found in either: what it is for. |
| [Example](playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) | playground-react | React | 49.3 | Both can appear elsewhere on the page, have a button that can react to focus and be pressed, and have a heading. | Only this one has a link that can be disabled and go somewhere, and has text that can be hidden. Not found in either: what it is for. |
| [Input.Search](../rhodist-pilot-ant-design/antd-input-search.md) | antd | React | 76.4 | Both have a link that can be disabled and go somewhere, and have a button that can show content and be pressed. | Only this one can appear elsewhere on the page, has a button that can react to focus, and has text that can be hidden. Only Input.Search has a link that can take focus, be pressed and show content. Not found in either: what it is for. |
