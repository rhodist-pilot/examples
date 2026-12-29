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
rhodist version: source-104857db1256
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

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 13 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 22 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 374 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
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
