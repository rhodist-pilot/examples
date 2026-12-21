---
name: Page
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/roving-focus-group/page.tsx
framework: React
written or installed: written
owner: none
score: 48.86
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few hardcoded values
  - few runtime dependencies
  - no known vulnerabilities
  - spacing tokens
  - state coverage
  - style overrides
  - test existence
  - theme compatibility
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Page

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Page
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Page"]{1.0000, 0.2743, 0.5000, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 0.0000, 0.3750, 1.0000}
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

- **Translatable text.** Wrap the 40 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["Page"]
  p1["ButtonGroup"] --> c
  p2["RovingFocusProvider"] --> c
  p3["RovingFocusToggle"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Page: [0.93, 0.50] radius: 8, color: #1a7f37
    Button: [0.62, 0.46]
    DialogFocusIssue: [0.58, 0.56]
    Home: [0.55, 0.56]
    App · playground-react: [0.50, 0.56]
    App · playground-react: [0.50, 0.56]
    App · playground-react: [0.50, 0.58]
    Example: [0.46, 0.51]
    ToastClose: [0.45, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button](repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-roving-focus-client-button.md) | @repo/ssr-testing | React | 46.4 | Both have a button that can react to focus, show content and be pressed. | Only this one has a heading. Not found in this one: what it is for. |
| [DialogFocusIssue](../rhodist-pilot-headlessui/playground-react-dialogfocusissue.md) | playground-react | React | 52.7 | Both have a button that can react to focus, show content and be pressed, and have a heading. | Only DialogFocusIssue can appear elsewhere on the page and appear only sometimes, and has room for content. Not found in either: what it is for. |
| [Home](../rhodist-pilot-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) | playground-react | React | 52.7 | Both have a button that can react to focus, show content and be pressed, and have a heading. | Only Home can appear elsewhere on the page and appear only sometimes, and has text. Not found in either: what it is for. |
| [App · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) | playground-react | React | 52.7 | Both have a button that can react to focus, show content and be pressed. | Only this one has a heading. Only App · playground-react can appear elsewhere on the page and appear only sometimes, and has room for content. Not found in either: what it is for. |
| [App · playground-react](../rhodist-pilot-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) | playground-react | React | 52.7 | Both have a button that can react to focus, show content and be pressed. | Only this one has a heading. Only App · playground-react can appear elsewhere on the page and appear only sometimes, and has room for content. Not found in either: what it is for. |
| [App · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) | playground-react | React | 53.5 | Both have a button that can react to focus, show content and be pressed. | Only this one has a heading. Only App · playground-react can appear elsewhere on the page and appear only sometimes, and has room for content. Not found in either: what it is for. |
| [Example](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) | playground-react | React | 49.3 | Both have a button that can react to focus and be pressed, and have a heading. | Only this one has a button that can show content. Only Example can appear elsewhere on the page and appear only sometimes, and has text. Not found in either: what it is for. |
| [ToastClose](../mui-base-ui/base-ui-react-toastclose.md) | @base-ui/react | React | 84.0 | Both have a button that can react to focus, show content and be pressed. | Only this one has a heading. Only ToastClose has a button that can be hidden. Not found in this one: what it is for. |
