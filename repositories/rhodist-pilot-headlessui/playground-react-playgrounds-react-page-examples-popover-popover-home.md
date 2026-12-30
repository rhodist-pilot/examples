---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/popover/popover.tsx
framework: React
written or installed: written
owner: none
score: 49.97
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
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
  curve c["Home"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.0000, 0.0000, 0.3750, 1.0000}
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

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["Home"]
  p1["ExampleMenu"] --> c
  p2["Popover"] --> c
  p3["Popover.Button"] --> c
  p4["Popover.Group"] --> c
  p5["Popover.Overlay"] --> c
  p6["Popover.Panel"] --> c
  p7["Transition"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home: [0.93, 0.50] radius: 8, color: #1a7f37
    Toggle: [0.31, 0.95]
    ContextMenuForceMountTest: [0.31, 0.93]
    ContextMenuTest: [0.31, 0.92]
    DropdownMenuForceMountTest: [0.31, 0.93]
    DropdownMenuTest: [0.31, 0.91]
    SelectValueLabelPersistTest: [0.30, 0.86]
    IconButtonNestedSlottable: [0.29, 0.31]
    ToolbarTest: [0.28, 0.81]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Toggle](../rhodist-pilot-known-components/fixture-feature-react-composition-toggle.md) | @fixture/feature-react-composition | React | 76.8 | Both can appear only sometimes, have a button that can show content and be pressed, and have text that can show content. | Only this one has a navigation that can carry a label, and has a button in a navigation and text in a navigation. Only Toggle has room for content in a button, room for content in text and text. Not found in either: what it is for. |
| [ContextMenuForceMountTest](../rhodist-pilot-bits-ui/tests-contextmenuforcemounttest.md) | tests | Svelte | 75.6 | Both can carry a label, have a button that can show content and be pressed, and have text that can show content. | Only this one has a navigation that can carry a label, and has a button in a navigation and text in a navigation. Only ContextMenuForceMountTest has a button that can carry a label, and has text in a main and a button in a main. Not found in this one: what it is for. |
| [ContextMenuTest](../rhodist-pilot-bits-ui/tests-contextmenutest.md) | tests | Svelte | 75.0 | Both can carry a label, have a button that can show content and be pressed, and have text that can show content. | Only this one has a navigation that can carry a label, and has a button in a navigation and text in a navigation. Only ContextMenuTest has a button that can carry a label, and has text in a main and a button in a main. Not found in this one: what it is for. |
| [DropdownMenuForceMountTest](../rhodist-pilot-bits-ui/tests-dropdownmenuforcemounttest.md) | tests | Svelte | 75.6 | Both can carry a label, have a button that can show content and be pressed, and have text that can show content. | Only this one has a navigation that can carry a label, and has a button in a navigation and text in a navigation. Only DropdownMenuForceMountTest has a button that can carry a label, and has text in a main and a button in a main. Not found in this one: what it is for. |
| [DropdownMenuTest](../rhodist-pilot-bits-ui/tests-dropdownmenutest.md) | tests | Svelte | 74.8 | Both can carry a label, have a button that can show content and be pressed, and have text that can show content. | Only this one has a navigation that can carry a label, and has a button in a navigation and text in a navigation. Only DropdownMenuTest has a button that can carry a label, and has text in a main and a button in a main. Not found in this one: what it is for. |
| [SelectValueLabelPersistTest](../rhodist-pilot-bits-ui/tests-selectvaluelabelpersisttest.md) | tests | Svelte | 71.7 | Both can appear only sometimes, have a button that can show content and be pressed, and have text that can show content. | Only this one has a navigation that can carry a label, and has a button in a navigation and text in a navigation. Only SelectValueLabelPersistTest has text in a main, a button in a main and a main. Not found in this one: what it is for. |
| [IconButtonNestedSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-iconbuttonnestedslottable.md) | @repo/ssr-testing | React | 38.8 | Both have a button that can show content and be pressed, and have text that can show content. | Only this one has a navigation that can carry a label, and has a button in a navigation and text in a navigation. Only IconButtonNestedSlottable has text. Not found in this one: what it is for. |
| [ToolbarTest](../rhodist-pilot-bits-ui/tests-toolbartest.md) | tests | Svelte | 68.4 | Both can carry a label, have a button that can show content and be pressed, and have text that can show content. | Only this one has a navigation that can carry a label, and has a button in a navigation and text in a navigation. Only ToolbarTest has a button that can carry a label, and has text in a main and a button in a main. Not found in this one: what it is for. |
