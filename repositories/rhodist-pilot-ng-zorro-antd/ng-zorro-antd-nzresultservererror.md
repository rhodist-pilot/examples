---
name: NzResultServerError
repository: rhodist-pilot/ng-zorro-antd
source: components/result/partial/server-error.component.ts
framework: Angular
written or installed: written
owner: none
score: 68.18
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - small files
  - state coverage
  - test existence
  - tree shakability
  - usage examples
  - usage guidance
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzResultServerError

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzResultServerError
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["NzResultServerError"]{1.0000, 1.0000, 0.0000, 0.0000, 0.5952, 0.9942, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 22.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 7.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **File size.** The component is 321 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["NzResultServerError"] --> u0["NzResult"]
```

**Components built on NzResultServerError**

- [NzResult](ng-zorro-antd-nzresult.md)

## Similarity

```mermaid
quadrantChart
    title NzResultServerError
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzResultServerError: [0.93, 0.50] radius: 8, color: #1a7f37
    ChangePriority: [0.20, 0.39]
    MobileMenuIcon: [0.20, 0.44]
    Remove: [0.20, 0.51]
    StopLoadingIcon: [0.20, 0.43]
    Accessibility: [0.20, 0.75]
    Accessibility16Filled: [0.20, 0.70]
    Accessibility16Regular: [0.20, 0.70]
    Accessibility20Filled: [0.20, 0.70]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ChangePriority](../rhodist-pilot-bits-ui/docs-changepriority.md) | docs | Svelte | 61.5 | Both are icons. Both can draw a picture, and have an icon. | — |
| [MobileMenuIcon](../rhodist-pilot-bits-ui/docs-mobilemenuicon.md) | docs | Svelte | 64.8 | Both are icons. Both can draw a picture, and have an icon. | — |
| [Remove](../rhodist-pilot-naive-ui/naive-ui-remove.md) | naive-ui | Vue | 68.9 | Both are icons. Both can draw a picture, and have an icon. | — |
| [StopLoadingIcon](../ant-design-x/ant-design-x-stoploadingicon.md) | @ant-design/x | React | 64.2 | Both are icons. Both can draw a picture, and have an icon. | Only StopLoadingIcon can show content. |
| [Accessibility](../07akioni-xicons/a/vicons-ionicons5-accessibility.md) | @vicons/ionicons5 | Vue | 82.9 | Both are icons. Both can draw a picture, and have an icon. | Only Accessibility has an icon that can show content. |
| [Accessibility16Filled](../microsoft-fluentui-system-icons/ac/es-accessibility16filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can draw a picture, and have an icon. | Only Accessibility16Filled has an icon that can show content. |
| [Accessibility16Regular](../microsoft-fluentui-system-icons/ac/es-accessibility16regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can draw a picture, and have an icon. | Only Accessibility16Regular has an icon that can show content. |
| [Accessibility20Filled](../microsoft-fluentui-system-icons/ac/es-accessibility20filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both are icons. Both can draw a picture, and have an icon. | Only Accessibility20Filled has an icon that can show content. |
