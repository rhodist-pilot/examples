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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 6 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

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

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
