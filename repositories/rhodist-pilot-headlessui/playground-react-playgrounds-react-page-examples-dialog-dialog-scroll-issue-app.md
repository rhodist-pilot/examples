---
name: App
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/dialog/dialog-scroll-issue.tsx
framework: React
written or installed: written
owner: none
score: 52.69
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
rhodist version: source-42e1f44fabbe
---

# App

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title App
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["App"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 12 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `dialog-scroll-issue.tsx:61`: Missing `href` attribute for the `a` element.

### Impact

```mermaid
flowchart LR
  p0["Dialog"] --> c["App"]
  p1["Dialog.Panel"] --> c
  p2["MyDialog"] --> c
  p3["Transition"] --> c
  p4["Transition.Child"] --> c
```

## Similarity

```mermaid
quadrantChart
    title App
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    App · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    Example: [0.41, 0.44]
    Home · playground-react: [0.37, 0.50]
    Home · playground-react: [0.37, 0.46]
    App · playground-react: [0.36, 0.50]
    App · playground-react: [0.36, 0.50]
    App · playground-react: [0.36, 0.51]
    DialogFocusIssue: [0.35, 0.50]
    Widget: [0.32, 0.18]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Example](playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) | playground-react | React | 49.3 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus and be pressed. | Only this one has a link that can be pressed and go somewhere. Only Example has a heading. Not found in either: what it is for. |
| [Home · playground-react](playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus and be pressed. | Only this one has a link that can be pressed and go somewhere. Only Home · playground-react has a button that can show content, and has a heading. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-dialog-dialog-home.md) | playground-react | React | 50.5 | Both can appear elsewhere on the page, have a button that can react to focus and be pressed, and have a link that can go somewhere. | Only this one has a link that can be pressed. Only Home · playground-react has a link that can be disabled, has text that can be hidden, and has a button that can show content. Not found in either: what it is for. |
| [App · playground-react](playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus and be pressed. | Only this one has a link that can be pressed and go somewhere. Only App · playground-react has a button that can show content. Not found in either: what it is for. |
| [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus and be pressed. | Only this one has a link that can be pressed and go somewhere. Only App · playground-react has a button that can show content. Not found in either: what it is for. |
| [App · playground-react](playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) | playground-react | React | 53.5 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus and be pressed. | Only this one has a link that can be pressed and go somewhere. Only App · playground-react has a button that can show content. Not found in either: what it is for. |
| [DialogFocusIssue](playground-react-dialogfocusissue.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus and be pressed. | Only this one has a link that can be pressed and go somewhere. Only DialogFocusIssue has a button that can show content, and has a heading. Not found in either: what it is for. |
| [Widget](../rhodist-pilot-known-components/fixture-scoring-button-bad-widget.md) | @fixture/scoring-button-bad | React | 33.4 | Both can be pressed, have a link that can go somewhere, and have text. | Only this one can appear elsewhere on the page and appear only sometimes, and has a button that can react to focus. Only Widget has text that can show content. Not found in either: what it is for. |
