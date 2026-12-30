---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/dialog/scrollable-page-with-dialog.tsx
framework: React
written or installed: written
owner: none
score: 45.52
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - form field name
  - form integration
  - no debug output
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

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Home"]{0.8261, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.8333, 0.3708, 0.0000, 0.0000, 0.3000, 1.0000}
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
- **Translatable text.** The component has 8 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Code Quality

- **Debug leftovers.** The component contains 13 debugging statements left over from development. Remove it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Dialog"] --> c["Home"]
  p1["Dialog.Panel"] --> c
  p2["Dialog.Title"] --> c
  p3["Transition"] --> c
  p4["Transition.Child"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    Example: [0.46, 0.56]
    Home · playground-react: [0.43, 0.62]
    Home · playground-react: [0.41, 0.58]
    DialogFocusIssue: [0.40, 0.62]
    NzTextEdit: [0.39, 0.90]
    Popover: [0.37, 0.70]
    App · playground-react: [0.36, 0.62]
    App · playground-react: [0.36, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Example](playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) | playground-react | React | 49.3 | Both can appear elsewhere on the page, have a button that can react to focus and be pressed, and have a heading. | Only this one has text that can be hidden, has an icon that can be hidden, and has a text field. Not found in Example: what it is for. |
| [Home · playground-react](playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, have a button that can react to focus and be pressed, and have a heading. | Only this one has text that can be hidden, has an icon that can be hidden, and has a text field. Only Home · playground-react has a button that can show content. Not found in Home · playground-react: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-dialog-dialog-home.md) | playground-react | React | 50.5 | Both can appear elsewhere on the page, have a button that can react to focus, have text that can be hidden, and have an icon that can be hidden. | Only Home · playground-react has a link that can be disabled and go somewhere, and has a button that can show content. Not found in Home · playground-react: what it is for. |
| [DialogFocusIssue](playground-react-dialogfocusissue.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, have a button that can react to focus and be pressed, and have a heading. | Only this one has text that can be hidden, has an icon that can be hidden, and has a text field. Only DialogFocusIssue has a button that can show content. Not found in DialogFocusIssue: what it is for. |
| [NzTextEdit](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztextedit.md) | ng-zorro-antd | Angular | 69.7 | Both are text fields. Both can react to focus and appear only sometimes, have a button that can be pressed, and have a text field. | Only this one can appear elsewhere on the page, has a button that can react to focus, and has text that can be hidden. Only NzTextEdit has a text field that can react to focus. |
| [Popover](playground-vue-popover.md) | playground-vue | Vue | 57.5 | Both can appear elsewhere on the page, be hidden and be pressed, and have a button that can react to focus. | Only this one has a text field, a heading and text. Only Popover has a button that can be hidden. Not found in Popover: what it is for. |
| [App · playground-react](playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus and be pressed. | Only this one has text that can be hidden, has an icon that can be hidden, and has a text field. Only App · playground-react has a button that can show content. Not found in App · playground-react: what it is for. |
| [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus and be pressed. | Only this one has text that can be hidden, has an icon that can be hidden, and has a text field. Only App · playground-react has a button that can show content. Not found in App · playground-react: what it is for. |
