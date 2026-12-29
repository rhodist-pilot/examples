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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Unfinished work.** The code contains 8 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 52 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 2541 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 6 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `index.mjs:32`: Catch parameter 'e' is caught but never used.
  - `index.mjs:1824`: Catch parameter 'error' is caught but never used.
  - `index.mjs:1840`: Catch parameter 'error' is caught but never used.
  - `index.mjs:1869`: Catch parameter 'error' is caught but never used.
  - `index.mjs:2015`: Catch parameter 'error' is caught but never used.
  - `index.mjs:2942`: Catch parameter 'err' is caught but never used.

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code, it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 75.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 13.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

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

- **Built-in elements, Valid roles, Missing accessibility details, Accessibility attributes, Accessibility values, Hidden controls, Labels from the page, Button names, Link names, Form field names, Image names, Custom content.** Not checked, because Rhodist could not work out from the source code what this component renders. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
