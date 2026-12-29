---
name: NzGraphDefs
repository: rhodist-pilot/ng-zorro-antd
source: components/graph/graph-defs.component.ts
framework: Angular
written or installed: written
owner: none
score: 74.39
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzGraphDefs

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzGraphDefs
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["NzGraphDefs"]{1.0000, 1.0000, 0.0000, 0.4000, 0.5952, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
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

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title NzGraphDefs
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzGraphDefs: [0.93, 0.50] radius: 8, color: #1a7f37
    ChangePriority: [0.05, 0.29]
    MobileMenuIcon: [0.05, 0.34]
    Remove: [0.05, 0.41]
    StopLoadingIcon: [0.05, 0.33]
    Accessibility: [0.04, 0.64]
    Accessibility16Filled: [0.04, 0.60]
    Accessibility16Regular: [0.04, 0.60]
    Accessibility20Filled: [0.04, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ChangePriority](../rhodist-pilot-bits-ui/docs-changepriority.md) | docs | Svelte | 61.5 | Both can draw a picture. | Not found in this one: what it is for. |
| [MobileMenuIcon](../rhodist-pilot-bits-ui/docs-mobilemenuicon.md) | docs | Svelte | 64.8 | Both can draw a picture. | Not found in this one: what it is for. |
| [Remove](../rhodist-pilot-naive-ui/naive-ui-remove.md) | naive-ui | Vue | 68.9 | Both can draw a picture. | Not found in this one: what it is for. |
| [StopLoadingIcon](../ant-design-x/ant-design-x-stoploadingicon.md) | @ant-design/x | React | 64.2 | Both can draw a picture. | Only StopLoadingIcon can show content. Not found in this one: what it is for. |
| [Accessibility](../07akioni-xicons/a/vicons-ionicons5-accessibility.md) | @vicons/ionicons5 | Vue | 82.9 | Both can draw a picture. | Only Accessibility has an icon that can show content. Not found in this one: what it is for. |
| [Accessibility16Filled](../microsoft-fluentui-system-icons/ac/es-accessibility16filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both can draw a picture. | Only Accessibility16Filled has an icon that can show content. Not found in this one: what it is for. |
| [Accessibility16Regular](../microsoft-fluentui-system-icons/ac/es-accessibility16regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both can draw a picture. | Only Accessibility16Regular has an icon that can show content. Not found in this one: what it is for. |
| [Accessibility20Filled](../microsoft-fluentui-system-icons/ac/es-accessibility20filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both can draw a picture. | Only Accessibility20Filled has an icon that can show content. Not found in this one: what it is for. |
