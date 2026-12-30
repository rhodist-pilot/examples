---
name: Print
repository: sveltejs/svelte
source: src/compiler/print/index.js
framework: Svelte
written or installed: installed
owner: none
score: 56.31
findings:
  - component description
  - element access
  - error containment
  - few runtime dependencies
  - few todos
  - import hygiene
  - loading state handling
  - simple functions
  - small files
  - style overrides
  - tree shakability
very similar components: none
component version: 5.57.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Print

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Print
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Print"]{1.0000, 0.5000, 0.0000, 0.1667, 0.4947, 1.0000, 0.0000, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 110.0 KB of code from outside its repository, mostly from esrap, @jridgewell/sourcemap-codec. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 28.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 124 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 859 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Print
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Print: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Built-in elements, Valid roles, Missing accessibility details, Accessibility attributes, Accessibility values, Hidden controls, Labels from the page, Button names, Link names, Form field names, Image names, Custom content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
