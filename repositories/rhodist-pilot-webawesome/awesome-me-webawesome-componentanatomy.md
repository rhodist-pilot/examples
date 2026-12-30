---
name: ComponentAnatomy
repository: rhodist-pilot/webawesome
source: packages/webawesome/docs/assets/scripts/component-anatomy.js
framework: Web Components
written or installed: written
author: Web Awesome
score: 57.27
findings:
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - loading state handling
  - no known vulnerabilities
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - test existence
  - tree shakability
  - usage examples
  - usage guidance
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ComponentAnatomy

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComponentAnatomy
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ComponentAnatomy"]{1.0000, 1.0000, 0.0000, 0.0000, 0.0000, 0.8795, 0.5000, 0.5000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code, it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 28.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **File size.** The component is 509 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ComponentAnatomy
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComponentAnatomy: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Built-in elements, Valid roles, Missing accessibility details, Accessibility attributes, Accessibility values, Hidden controls, Labels from the page, Button names, Link names, Form field names, Image names, Custom content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
