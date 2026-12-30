---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/menu/multiple-elements.tsx
framework: React
written or installed: written
owner: none
score: 52.28
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - form integration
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
rhodist version: source-253f0ffe9790
---

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Home"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 16 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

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

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Dropdown"] --> c["Home"]
  p1["Menu"] --> c
  p2["Menu.Button"] --> c
  p3["Menu.Item"] --> c
  p4["Menu.Items"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.44, 0.51]
    Home · playground-react: [0.44, 0.48]
    Home · playground-react: [0.40, 0.47]
    Home · playground-react: [0.40, 0.47]
    Home · playground-react: [0.38, 0.42]
    DialogDemo: [0.36, 0.61]
    AccordionDemoCheckoutSteps: [0.34, 0.66]
    Searchbar: [0.34, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home · playground-react](playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) | playground-react | React | 52.7 | Both have a link that can be disabled and go somewhere, and have an icon in text. | Only this one has a text field that can show a hint. Not found in Home · playground-react: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) | playground-react | React | 51.2 | Both have a link that can be disabled and go somewhere, and have an icon in text. | Only this one has a text field that can show a hint. Not found in Home · playground-react: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-floating-ui-home.md) | playground-react | React | 50.6 | Both have a link that can be disabled and go somewhere, and have an icon in text. | Only this one has a text field that can show a hint. Only Home · playground-react can appear elsewhere on the page and appear only sometimes. Not found in Home · playground-react: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-popper-home.md) | playground-react | React | 50.6 | Both have a link that can be disabled and go somewhere, and have an icon in text. | Only this one has a text field that can show a hint. Only Home · playground-react can appear elsewhere on the page and appear only sometimes. Not found in Home · playground-react: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-multiple-elements-home.md) | playground-react | React | 47.2 | Both are text fields. Both have a text field that can show a hint, and have an icon in text. | Only this one has a link that can be disabled and go somewhere. Only Home · playground-react can be read-only and appear elsewhere on the page, and has text that can show content. |
| [DialogDemo](../rhodist-pilot-bits-ui/docs-dialogdemo.md) | docs | Svelte | 58.7 | Both are text fields. Both have a text field that can show a hint, and have text. | Only this one has a link that can be disabled and go somewhere. Only DialogDemo has a text field that can work in a form. |
| [AccordionDemoCheckoutSteps](../rhodist-pilot-bits-ui/docs-accordiondemocheckoutsteps.md) | docs | Svelte | 61.8 | Both are text fields. Both can show content, have a text field that can show a hint, and have text. | Only this one has a link that can be disabled and go somewhere. Only AccordionDemoCheckoutSteps has a text field that can work in a form, has text that can show content, and has a heading. |
| [Searchbar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-searchbar.md) | ng-zorro-antd | Angular | 66.9 | Both are text fields. Both have a text field that can show a hint. | Only this one has a link that can be disabled and go somewhere. Only Searchbar has a text field that can react to focus. |
