---
name: Popover
repository: rhodist-pilot/headlessui
source: playgrounds/vue/src/components/popover/popover.vue
framework: Vue
written or installed: written
owner: none
score: 57.5
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - no known vulnerabilities
  - pluralization
  - small dependency tree
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Popover

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Popover
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Popover"]{1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.4320, 0.0000, 0.0000, 0.7500, 1.0000}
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
- **Translatable text.** Wrap the 10 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 10 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 66279 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 79 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Popover · @headlessui/vue"] --> c["Popover · playground-vue"]
  p1["PopoverButton"] --> c
  p2["PopoverGroup"] --> c
  p3["PopoverOverlay"] --> c
  p4["PopoverPanel"] --> c
  p5["Portal"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Popover
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Popover: [0.93, 0.50] radius: 8, color: #1a7f37
    ToastClose: [0.51, 0.94]
    App · playground-react: [0.40, 0.42]
    App · playground-react: [0.40, 0.42]
    App · playground-react: [0.40, 0.43]
    PopoverPanel: [0.39, 0.84]
    Home: [0.37, 0.30]
    Dialog: [0.36, 0.80]
    DialogFocusIssue: [0.36, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToastClose](../mui-base-ui/base-ui-react-toastclose.md) | @base-ui/react | React | 84.0 | Both can be pressed, and have a button that can be hidden and react to focus. | Only this one can appear elsewhere on the page and appear only sometimes. Not found in this one: what it is for. |
| [App · playground-react](playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, be pressed and appear only sometimes, and have a button that can react to focus. | Only this one has a button that can be hidden. Only App · playground-react has room for content. Not found in either: what it is for. |
| [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, be pressed and appear only sometimes, and have a button that can react to focus. | Only this one has a button that can be hidden. Only App · playground-react has room for content. Not found in either: what it is for. |
| [App · playground-react](playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) | playground-react | React | 53.5 | Both can appear elsewhere on the page, be pressed and appear only sometimes, and have a button that can react to focus. | Only this one has a button that can be hidden. Only App · playground-react has room for content. Not found in either: what it is for. |
| [PopoverPanel](headlessui-react-popoverpanel.md) | @headlessui/react | React | 78.1 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus. | Only this one can be pressed, and has a button that can be hidden. Not found in either: what it is for. |
| [Home](playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) | playground-react | React | 45.5 | Both can appear elsewhere on the page, be hidden and be pressed, and have a button that can react to focus. | Only this one has a button that can be hidden. Only Home has a text field, a heading and text. Not found in this one: what it is for. |
| [Dialog](headlessui-react-dialog.md) | @headlessui/react | React | 75.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus. | Only this one can be pressed, and has a button that can be hidden. Only Dialog has room for content. Not found in either: what it is for. |
| [DialogFocusIssue](playground-react-dialogfocusissue.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, be pressed and appear only sometimes, and have a button that can react to focus. | Only this one has a button that can be hidden. Only DialogFocusIssue has a heading and room for content. Not found in either: what it is for. |
