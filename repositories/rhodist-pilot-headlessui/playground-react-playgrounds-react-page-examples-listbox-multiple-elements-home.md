---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/listbox/multiple-elements.tsx
framework: React
written or installed: written
owner: none
score: 47.19
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - form integration
  - labels from page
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
rhodist version: source-104857db1256
---

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Home"]{0.8125, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.8333, 0.3708, 0.4571, 0.0000, 0.3000, 1.0000}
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

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 3 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Code Quality

- **Debug leftovers.** The component contains 1 debugging statement left over from development. Remove it. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `multiple-elements.tsx:45`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Listbox"] --> c["Home"]
  p1["Listbox.Button"] --> c
  p2["Listbox.Label"] --> c
  p3["Listbox.Option"] --> c
  p4["Listbox.Options"] --> c
  p5["PeopleList"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionDemoCheckoutSteps: [0.40, 0.74]
    Home · playground-react: [0.38, 0.58]
    DialogDemo: [0.36, 0.69]
    Searchbar: [0.34, 0.83]
    Home · playground-react: [0.34, 0.58]
    Home · playground-react: [0.34, 0.58]
    Home · playground-react: [0.32, 0.47]
    Field: [0.32, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionDemoCheckoutSteps](../rhodist-pilot-bits-ui/docs-accordiondemocheckoutsteps.md) | docs | Svelte | 61.8 | Both are text fields. Both have a text field that can show a hint, and have text that can show content. | Only this one can be read-only, appear elsewhere on the page and be hidden. Only AccordionDemoCheckoutSteps has a text field that can work in a form, and has a heading. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-multiple-elements-home.md) | playground-react | React | 52.3 | Both are text fields. Both have a text field that can show a hint, and have an icon in text. | Only this one can be read-only and appear elsewhere on the page, and has text that can show content. Only Home · playground-react has a link that can be disabled and go somewhere. |
| [DialogDemo](../rhodist-pilot-bits-ui/docs-dialogdemo.md) | docs | Svelte | 58.7 | Both are text fields. Both have a text field that can show a hint, and have text. | Only this one can be read-only and appear elsewhere on the page, and has text that can show content. Only DialogDemo has a text field that can work in a form. |
| [Searchbar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-searchbar.md) | ng-zorro-antd | Angular | 66.9 | Both are text fields. Both have a text field that can show a hint. | Only this one can be read-only and appear elsewhere on the page, and has text that can show content. Only Searchbar has a text field that can react to focus. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md) | playground-react | React | 52.2 | Both can be read-only, appear elsewhere on the page and be hidden, and have text that can show content. | Only this one has a text field that can show a hint. Not found in Home · playground-react: what it is for. |
| [Home · playground-react](playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) | playground-react | React | 52.2 | Both can be read-only, appear elsewhere on the page and be hidden, and have text that can show content. | Only this one has a text field that can show a hint. Not found in Home · playground-react: what it is for. |
| [Home · playground-react](playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) | playground-react | React | 45.5 | Both are text fields. Both can appear elsewhere on the page, be hidden and appear only sometimes, and have a text field. | Only this one can be read-only, has a text field that can show a hint, and has text that can show content. Only Home · playground-react has a button that can react to focus and be pressed, and has a heading. |
| [Field](../rhodist-pilot-known-components/fixture-feature-lit-base-class-field.md) | @fixture/feature-lit-base-class | Lit | 88.7 | Both are text fields. Both have a text field that can show a hint, and have text that can show content. | Only this one can be read-only, appear elsewhere on the page and be hidden. Only Field has a text field that can carry a description, be marked invalid and react to focus. |
