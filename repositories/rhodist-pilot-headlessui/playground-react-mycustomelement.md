---
name: MyCustomElement
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/dialog/dialog-with-shadow-children.tsx
framework: Web Components
written or installed: written
owner: none
score: 56.13
findings:
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - no known vulnerabilities
  - small dependency tree
  - ssr compatibility
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# MyCustomElement

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MyCustomElement
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["MyCustomElement"]{1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: shadow. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title MyCustomElement
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MyCustomElement: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Built-in elements, Valid roles, Missing accessibility details, Accessibility attributes, Accessibility values, Hidden controls, Labels from the page, Button names, Link names, Form field names, Image names, Custom content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
