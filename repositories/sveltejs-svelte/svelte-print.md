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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 110.0 KB of code from outside its repository, most of it from esrap, @jridgewell/sourcemap-codec. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 28091 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 124. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 859 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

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

- **Semantic elements, Valid roles, Required annotations, Defined annotations, Annotation values, Exposed controls, Labels from the page, Button names, Link names, Form field names, Image names, Composed content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
