---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/switch/switch-with-pure-tailwind.tsx
framework: React
written or installed: written
owner: none
score: 47.67
findings:
  - button name
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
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
rhodist version: source-104857db1256
---

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Home"]{0.6923, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.0000, 0.3750, 1.0000}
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

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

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

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Switch"] --> c["Home"]
  p1["Switch.Group"] --> c
  p2["Switch.Label"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.59, 0.51]
    Home · playground-react: [0.25, 0.43]
    Home · playground-react: [0.25, 0.43]
    Home · playground-react: [0.25, 0.43]
    Home · playground-react: [0.23, 0.42]
    Home · playground-react: [0.23, 0.42]
    Checkbox: [0.22, 0.97]
    Combobox: [0.22, 0.88]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-tabs-tabs-with-pure-tailwind-home.md) | playground-react | React | 48.4 | Both can be read-only and appear elsewhere on the page, and have a button that can change a value and be on or off. | Only Home · playground-react has text that can show content. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) | playground-react | React | 43.3 | Both can be read-only, appear elsewhere on the page, change a value and be hidden. | Only this one has a button that can be on or off. Only Home · playground-react can hold a value, has text that can show content, and has an icon in text. Not found in either: what it is for. |
| [Home · playground-react](playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md) | playground-react | React | 43.3 | Both can be read-only, appear elsewhere on the page, change a value and be hidden. | Only this one has a button that can be on or off. Only Home · playground-react can hold a value, has text that can show content, and has an icon in text. Not found in either: what it is for. |
| [Home · playground-react](playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) | playground-react | React | 43.3 | Both can be read-only, appear elsewhere on the page, change a value and be hidden. | Only this one has a button that can be on or off. Only Home · playground-react can hold a value, has text that can show content, and has an icon in text. Not found in either: what it is for. |
| [Home · playground-react](playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md) | playground-react | React | 43.2 | Both can be read-only, appear elsewhere on the page, change a value and be hidden. | Only this one has a button that can be on or off. Only Home · playground-react can hold a value, has an image that can show an image or media, and has text that can show content. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) | playground-react | React | 42.8 | Both can be read-only, appear elsewhere on the page, change a value and be hidden. | Only this one has a button that can be on or off. Only Home · playground-react can hold a value, has an image that can show an image or media, and has text that can show content. Not found in either: what it is for. |
| [Checkbox](headlessui-react-checkbox.md) | @headlessui/react | React | 78.5 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Only this one has a button that can change a value and be on or off, and has text. Not found in either: what it is for. |
| [Combobox](headlessui-react-combobox.md) | @headlessui/react | React | 70.3 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Only this one has a button that can change a value and be on or off, and has text. Not found in either: what it is for. |
