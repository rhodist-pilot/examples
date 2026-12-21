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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 22939 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7185 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **File size.** The component is 321 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
