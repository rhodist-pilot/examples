---
name: App
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/combinations/form.tsx
framework: React
written or installed: written
owner: none
score: 50.42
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
  - simple functions
  - small dependency tree
  - small files
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# App

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title App
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["App"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.8295, 0.3708, 0.4500, 0.0000, 0.3750, 1.0000}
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

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 13 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 22. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 374 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `form.tsx:258`: Parameter 'location' is declared but never used. Unused parameters should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["Combobox"] --> c["App"]
  p1["Combobox.Input"] --> c
  p2["Combobox.Option"] --> c
  p3["Combobox.Options"] --> c
  p4["Field"] --> c
  p5["Input"] --> c
  p6["Label"] --> c
  p7["Listbox"] --> c
  p8["Listbox.Button"] --> c
  p9["Listbox.Option"] --> c
  p10["7 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title App
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    App: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.45, 0.48]
    Home · playground-react: [0.45, 0.45]
    Form · next: [0.31, 0.78]
    Form · base-ui/react: [0.30, 0.97]
    Form · naive-ui: [0.30, 0.70]
    Home · playground-react: [0.29, 0.51]
    Menu.LinkItem: [0.29, 0.97]
    Card: [0.28, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md) | playground-react | React | 48.9 | Both are forms. Both can be read-only and appear elsewhere on the page, have a form that can submit a form, and have text that can show content. | Only this one has a link that can open somewhere else and go somewhere, and has a link in a group. Only Home · playground-react has an icon that can be pressed, and has room for content in a form. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md) | playground-react | React | 47.3 | Both are forms. Both can be read-only and appear elsewhere on the page, have a form that can submit a form, and have text that can show content. | Only this one has a link that can open somewhere else and go somewhere, and has a link in a group. Only Home · playground-react has an icon that can be pressed, and has room for content in a form. |
| [Form · next](../vercel-next-js/next-form.md) | next | React | 67.2 | Both are forms. Both can appear only sometimes and show content, and have a form that can submit a form. | Only this one can be read-only, and has a link that can open somewhere else and go somewhere. Only Form · next has a form that can show content. |
| [Form · @base-ui/react](../mui-base-ui/base-ui-react-form.md) | @base-ui/react | React | 79.6 | Both are forms. Both can show content, and have a form that can submit a form. | Only this one can be read-only, and has a link that can open somewhere else and go somewhere. Only Form · @base-ui/react has a form that can show content. |
| [Form · naive-ui](../rhodist-pilot-naive-ui/naive-ui-form.md) | naive-ui | Vue | 62.5 | Both are forms. Both can show content, and have a form that can submit a form. | Only this one can be read-only, and has a link that can open somewhere else and go somewhere. Only Form · naive-ui has a form that can show content, and has room for content in a form. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-radio-group-radio-group-home.md) | playground-react | React | 51.3 | Both can be read-only and appear elsewhere on the page, have a link that can go somewhere, and have text that can show content. | Only this one has a form that can submit a form, has a link that can open somewhere else, and has a link in a group. Only Home · playground-react has a heading in text, a group and a link. Not found in Home · playground-react: what it is for. |
| [Menu.LinkItem](../rhodist-pilot-spark-web/spark-ui-components-menu-linkitem.md) | @spark-ui/components | React | 84.1 | Both can appear only sometimes, have a link that can open somewhere else and go somewhere, and have text that can show content. | This one is a form and Menu.LinkItem is a link. Only this one can be read-only and appear elsewhere on the page, and has a form that can submit a form. Only Menu.LinkItem has an icon in a link, text in a link and room for content in text. |
| [Card](../rhodist-pilot-spark-web/spark-documentation-helpers-card-index-card.md) | spark | React | 66.9 | Both can appear only sometimes, have a link that can open somewhere else and go somewhere, and have text that can show content. | This one is a form and Card is a link. Only this one can be read-only and appear elsewhere on the page, and has a form that can submit a form. Only Card has a separator in a link, room for content in a link and text in a link. |
