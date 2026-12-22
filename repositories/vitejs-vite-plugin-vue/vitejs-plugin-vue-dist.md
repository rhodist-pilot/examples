---
name: Dist
repository: vitejs/vite-plugin-vue
source: dist/index.mjs
framework: Vue
written or installed: installed
author: Evan You
score: 62.5
findings:
  - component description
  - element access
  - few todos
  - loading state handling
  - simple functions
  - small files
  - ssr compatibility
  - tree shakability
very similar components: none
component version: 5.2.4
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Dist

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dist
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Dist"]{1.0000, 0.5000, 0.0000, 0.5000, 0.5000, 1.0000, 0.5000, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 8 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 52. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 2541 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 6 errors. This does not affect the score. _Effort: medium._
  - `index.mjs:32`: Catch parameter 'e' is caught but never used.
  - `index.mjs:1824`: Catch parameter 'error' is caught but never used.
  - `index.mjs:1840`: Catch parameter 'error' is caught but never used.
  - `index.mjs:1869`: Catch parameter 'error' is caught but never used.
  - `index.mjs:2015`: Catch parameter 'error' is caught but never used.
  - `index.mjs:2942`: Catch parameter 'err' is caught but never used.

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing; it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 75488 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 13561 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

### Other versions in this audit

The organization also uses these versions of this component. Each is scored separately.

| Version | Where | Score |
| :--- | :--- | ---: |
| 5.0.5 | installed from vitejs/vite-plugin-vue | 62.5 |

## Similarity

```mermaid
quadrantChart
    title Dist
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dist: [0.93, 0.50] radius: 8, color: #1a7f37
```

Too little of this component could be read to compare it with others.

## What could not be checked

- **Semantic elements, Valid roles, Required annotations, Defined annotations, Annotation values, Exposed controls, Labels from the page, Button names, Link names, Form field names, Image names, Composed content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
