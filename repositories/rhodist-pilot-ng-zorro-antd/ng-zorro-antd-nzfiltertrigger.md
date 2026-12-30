---
name: NzFilterTrigger
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/addon/filter-trigger.component.ts
framework: Angular
written or installed: written
owner: none
score: 63.96
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - loading state handling
  - state coverage
  - test existence
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzFilterTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzFilterTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzFilterTrigger"]{1.0000, 0.8000, 0.0000, 0.0000, 0.5952, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzActive, nzDropdownMenu, nzVisible, nzBackdrop, onNzVisibleChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 127.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 18.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: nzActive, nzVisible, nzBackdrop. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzFilterTrigger"] --> u0["NzTableFilter"]
```

**Components built on NzFilterTrigger**

- [NzTableFilter](ng-zorro-antd-nztablefilter.md)

## Similarity

```mermaid
quadrantChart
    title NzFilterTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzFilterTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    Badge · acme/react: [0.52, 0.30]
    Badge · docs: [0.52, 0.36]
    Badge · fixture/feature-react-wrapper: [0.52, 0.86]
    Blockquote · docs: [0.52, 0.36]
    Blockquote · naive-ui: [0.52, 0.65]
    Chip.Content: [0.52, 0.72]
    Chip.LeadingIcon: [0.52, 0.69]
    Chip.TrailingIcon: [0.52, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Badge · @acme/react](../rhodist-pilot-acme-design-system/acme-react-badge.md) | @acme/react | React | 51.8 | Both have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [Badge · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md) | docs | Svelte | 55.4 | Both have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Badge · @fixture/feature-react-wrapper](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badge.md) | @fixture/feature-react-wrapper | React | 85.8 | Both have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [Blockquote · docs](../rhodist-pilot-bits-ui/docs-blockquote.md) | docs | Svelte | 55.4 | Both have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Blockquote · naive-ui](../rhodist-pilot-naive-ui/naive-ui-blockquote.md) | naive-ui | Vue | 73.1 | Both have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Chip.Content](../rhodist-pilot-spark-web/spark-ui-components-chip-content.md) | @spark-ui/components | React | 77.4 | Both have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [Chip.LeadingIcon](../rhodist-pilot-spark-web/spark-ui-components-chip-leadingicon.md) | @spark-ui/components | React | 75.4 | Both have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [Chip.TrailingIcon](../rhodist-pilot-spark-web/spark-ui-components-chip-trailingicon.md) | @spark-ui/components | React | 75.4 | Both have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
