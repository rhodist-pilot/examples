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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 10 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 10 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 66.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 79 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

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
    ToastClose: [0.51, 0.97]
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
| [ToastClose](../mui-base-ui/base-ui-react-toastclose.md) | @base-ui/react | React | 85.5 | Both can be pressed, and have a button that can be hidden and react to focus. | Only this one can appear elsewhere on the page and appear only sometimes. Not found in this one: what it is for. |
| [App · playground-react](playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, be pressed and appear only sometimes, and have a button that can react to focus. | Only this one has a button that can be hidden. Only App · playground-react has room for content. Not found in either: what it is for. |
| [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, be pressed and appear only sometimes, and have a button that can react to focus. | Only this one has a button that can be hidden. Only App · playground-react has room for content. Not found in either: what it is for. |
| [App · playground-react](playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) | playground-react | React | 53.5 | Both can appear elsewhere on the page, be pressed and appear only sometimes, and have a button that can react to focus. | Only this one has a button that can be hidden. Only App · playground-react has room for content. Not found in either: what it is for. |
| [PopoverPanel](headlessui-react-popoverpanel.md) | @headlessui/react | React | 78.1 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus. | Only this one can be pressed, and has a button that can be hidden. Not found in either: what it is for. |
| [Home](playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) | playground-react | React | 45.5 | Both can appear elsewhere on the page, be hidden and be pressed, and have a button that can react to focus. | Only this one has a button that can be hidden. Only Home has a text field, a heading and text. Not found in this one: what it is for. |
| [Dialog](headlessui-react-dialog.md) | @headlessui/react | React | 75.7 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can react to focus. | Only this one can be pressed, and has a button that can be hidden. Only Dialog has room for content. Not found in either: what it is for. |
| [DialogFocusIssue](playground-react-dialogfocusissue.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, be pressed and appear only sometimes, and have a button that can react to focus. | Only this one has a button that can be hidden. Only DialogFocusIssue has a heading and room for content. Not found in either: what it is for. |
