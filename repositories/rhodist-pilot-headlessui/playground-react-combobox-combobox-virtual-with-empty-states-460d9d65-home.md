---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/combobox/combobox-virtual-with-empty-states.tsx
framework: React
written or installed: written
owner: none
score: 50.65
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - few todos
  - no known vulnerabilities
  - simple functions
  - small dependency tree
  - ssr compatibility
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
  curve c["Home"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.9000, 0.3708, 0.2000, 0.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 4 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Combobox"] --> c["Home"]
  p1["Combobox.Button"] --> c
  p2["Combobox.Input"] --> c
  p3["Combobox.Label"] --> c
  p4["Combobox.Option"] --> c
  p5["Combobox.Options"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.35, 0.38]
    Home · playground-react: [0.35, 0.38]
    Home · playground-react: [0.35, 0.38]
    Home · playground-react: [0.33, 0.40]
    NzCheckList: [0.32, 0.83]
    NzCheckListContent: [0.32, 0.84]
    Home · playground-react: [0.31, 0.38]
    Home · playground-react: [0.31, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) | playground-react | React | 43.3 | Both can be read-only, appear elsewhere on the page, hold a value and change a value. | Only this one has a button that can show content and be pressed, and has a heading. Not found in either: what it is for. |
| [Home · playground-react](playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md) | playground-react | React | 43.3 | Both can be read-only, appear elsewhere on the page, hold a value and change a value. | Only this one has a button that can show content and be pressed, and has a heading. Not found in either: what it is for. |
| [Home · playground-react](playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) | playground-react | React | 43.3 | Both can be read-only, appear elsewhere on the page, hold a value and change a value. | Only this one has a button that can show content and be pressed, and has a heading. Not found in either: what it is for. |
| [Home · playground-react](playground-react-react-page-examples-combobox-combobox-virtualized-cded9e83-home.md) | playground-react | React | 44.7 | Both can be read-only, appear elsewhere on the page, hold a value and change a value. | Only this one has a button that can show content and be pressed, and has a heading. Only Home · playground-react has an option in a combo box. Not found in this one: what it is for. |
| [NzCheckList](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzchecklist.md) | ng-zorro-antd | Angular | 70.2 | Both can hold a value and change a value, and have a button that can show content and be pressed. | Only this one can be read-only, appear elsewhere on the page and be hidden. Only NzCheckList has a heading that can show content. Not found in either: what it is for. |
| [NzCheckListContent](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzchecklistcontent.md) | ng-zorro-antd | Angular | 71.0 | Both can hold a value and change a value, and have a button that can show content and be pressed. | Only this one can be read-only, appear elsewhere on the page and be hidden. Only NzCheckListContent has a heading that can show content. Not found in either: what it is for. |
| [Home · playground-react](playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md) | playground-react | React | 43.2 | Both can be read-only, appear elsewhere on the page, hold a value and change a value. | Only this one has a button that can show content and be pressed. Only Home · playground-react has an image that can show an image or media. Not found in either: what it is for. |
| [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) | playground-react | React | 42.8 | Both can be read-only, appear elsewhere on the page, hold a value and change a value. | Only this one has a button that can show content and be pressed. Only Home · playground-react has an image that can show an image or media. Not found in either: what it is for. |
