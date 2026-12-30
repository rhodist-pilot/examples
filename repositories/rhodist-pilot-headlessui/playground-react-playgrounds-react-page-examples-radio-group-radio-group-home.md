---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/radio-group/radio-group.tsx
framework: React
written or installed: written
owner: none
score: 51.29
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
  curve c["Home"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.3200, 0.0000, 0.3750, 1.0000}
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

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 3 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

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
  p0["RadioGroup"] --> c["Home"]
  p1["RadioGroup.Option"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    App: [0.29, 0.49]
    DocsPager: [0.28, 0.67]
    Home · playground-react: [0.28, 0.51]
    Home · playground-react: [0.28, 0.51]
    Home · playground-react: [0.26, 0.49]
    Home · playground-react: [0.25, 0.49]
    Home · playground-react: [0.25, 0.49]
    SelectItemIndicator: [0.25, 0.83]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [App](playground-react-playgrounds-react-page-examples-combinations-form-app.md) | playground-react | React | 50.5 | Both can be read-only and appear elsewhere on the page, have a link that can go somewhere, and have text that can show content. | Only this one has a heading in text, a group and a link. Only App has a form that can submit a form, has a link that can open somewhere else, and has a link in a group. Not found in this one: what it is for. |
| [DocsPager](../rhodist-pilot-bits-ui/docs-docspager.md) | docs | Svelte | 61.6 | Both can appear only sometimes, have a link that can go somewhere, and have text that can show content. | Only this one can be read-only, appear elsewhere on the page and be hidden. Only DocsPager has text in a link. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md) | playground-react | React | 52.2 | Both can be read-only, appear elsewhere on the page and be hidden, and have text that can show content. | Only this one has a link that can go somewhere, and has a heading in text and an icon in a group. Only Home · playground-react has an icon in text and text. Not found in either: what it is for. |
| [Home · playground-react](playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) | playground-react | React | 52.2 | Both can be read-only, appear elsewhere on the page and be hidden, and have text that can show content. | Only this one has a link that can go somewhere, and has a heading in text and an icon in a group. Only Home · playground-react has an icon in text and text. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-dialog-dialog-home.md) | playground-react | React | 50.5 | Both can appear elsewhere on the page and be hidden, have a link that can go somewhere, and have text that can show content. | Only this one can be read-only, and has a heading in text and an icon in a group. Only Home · playground-react has a link that can be disabled, and has a button that can react to focus and show content. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-floating-ui-home.md) | playground-react | React | 50.6 | Both can appear elsewhere on the page and appear only sometimes, and have a link that can go somewhere. | Only this one can be read-only and be hidden, and has text that can show content. Only Home · playground-react has a link that can be disabled, and has an icon in text. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-popper-home.md) | playground-react | React | 50.6 | Both can appear elsewhere on the page and appear only sometimes, and have a link that can go somewhere. | Only this one can be read-only and be hidden, and has text that can show content. Only Home · playground-react has a link that can be disabled, and has an icon in text. Not found in either: what it is for. |
| [SelectItemIndicator](../rhodist-pilot-primitives/radix-ui-react-select-selectitemindicator.md) | @radix-ui/react-select | React | 71.1 | Both can appear elsewhere on the page, be hidden and appear only sometimes, and have text that can show content. | Only this one can be read-only, has a link that can go somewhere, and has an icon that can draw a picture. Not found in this one: what it is for. Not found in SelectItemIndicator: what it is for and what it is made of. |
