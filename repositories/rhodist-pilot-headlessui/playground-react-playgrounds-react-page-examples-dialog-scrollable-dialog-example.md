---
name: Example
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/dialog/scrollable-dialog.tsx
framework: React
written or installed: written
owner: none
score: 49.28
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - no known vulnerabilities
  - pluralization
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

# Example

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Example
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Example"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.9167, 0.3708, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 6 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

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

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Dialog"] --> c["Example"]
  p1["Dialog.Panel"] --> c
  p2["Dialog.Title"] --> c
  p3["ExclamationIcon"] --> c
  p4["Transition.Child"] --> c
  p5["Transition.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Example
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Example: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.63, 0.56]
    DialogFocusIssue: [0.60, 0.56]
    App · playground-react: [0.54, 0.56]
    App · playground-react: [0.54, 0.56]
    App · playground-react: [0.54, 0.57]
    Dialog: [0.47, 0.94]
    Home · playground-react: [0.46, 0.44]
    Page: [0.46, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home · playground-react](playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, have a button that can react to focus and be pressed, and have a heading. | Only Home · playground-react has a button that can show content. Not found in either: what it is for. |
| [DialogFocusIssue](playground-react-dialogfocusissue.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, have a button that can react to focus and be pressed, and have a heading. | Only this one has text. Only DialogFocusIssue has a button that can show content. Not found in either: what it is for. |
| [App · playground-react](playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus and be pressed. | Only this one has a heading and text. Only App · playground-react has a button that can show content. Not found in either: what it is for. |
| [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus and be pressed. | Only this one has a heading and text. Only App · playground-react has a button that can show content. Not found in either: what it is for. |
| [App · playground-react](playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) | playground-react | React | 53.5 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus and be pressed. | Only this one has a heading and text. Only App · playground-react has a button that can show content. Not found in either: what it is for. |
| [Dialog](headlessui-react-dialog.md) | @headlessui/react | React | 75.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus. | Only this one has a button that can be pressed, and has a heading and text. Not found in either: what it is for. |
| [Home · playground-react](playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) | playground-react | React | 45.5 | Both can appear elsewhere on the page, have a button that can react to focus and be pressed, and have a heading. | Only Home · playground-react has text that can be hidden, has an icon that can be hidden, and has a text field. Not found in this one: what it is for. |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-page-page.md) | @repo/ssr-testing | React | 48.9 | Both have a button that can react to focus and be pressed, and have a heading. | Only this one can appear elsewhere on the page and appear only sometimes, and has text. Only Page has a button that can show content. Not found in either: what it is for. |
