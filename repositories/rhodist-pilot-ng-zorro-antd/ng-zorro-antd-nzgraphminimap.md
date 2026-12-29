---
name: NzGraphMinimap
repository: rhodist-pilot/ng-zorro-antd
source: components/graph/graph-minimap.component.ts
framework: Angular
written or installed: written
owner: none
score: 73.54
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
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

# NzGraphMinimap

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzGraphMinimap
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["NzGraphMinimap"]{1.0000, 1.0000, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 0.7500, 1.0000, 1.0000}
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
- **Bundle size.** The component's code is 95.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 17.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 89.0 KB of code from outside its repository, mostly from d3-selection, d3-transition, d3-color. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzGraphMinimap
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzGraphMinimap: [0.93, 0.50] radius: 8, color: #1a7f37
    Accessibility: [0.05, 0.66]
    Accessibility16Filled: [0.05, 0.61]
    Accessibility16Regular: [0.05, 0.61]
    Accessibility20Filled: [0.05, 0.61]
    Accessibility20Regular: [0.05, 0.61]
    Accessibility24Filled: [0.05, 0.61]
    Accessibility24Regular: [0.05, 0.61]
    Accessibility28Filled: [0.05, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accessibility](../07akioni-xicons/a/vicons-ionicons5-accessibility.md) | @vicons/ionicons5 | Vue | 82.9 | Both have an icon. | Only Accessibility has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [Accessibility16Filled](../microsoft-fluentui-system-icons/ac/es-accessibility16filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon. | Only Accessibility16Filled has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [Accessibility16Regular](../microsoft-fluentui-system-icons/ac/es-accessibility16regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon. | Only Accessibility16Regular has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [Accessibility20Filled](../microsoft-fluentui-system-icons/ac/es-accessibility20filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon. | Only Accessibility20Filled has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [Accessibility20Regular](../microsoft-fluentui-system-icons/ac/es-accessibility20regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon. | Only Accessibility20Regular has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [Accessibility24Filled](../microsoft-fluentui-system-icons/ac/es-accessibility24filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon. | Only Accessibility24Filled has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [Accessibility24Regular](../microsoft-fluentui-system-icons/ac/es-accessibility24regular.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon. | Only Accessibility24Regular has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [Accessibility28Filled](../microsoft-fluentui-system-icons/ac/es-accessibility28filled.md) | microsoft/fluentui-system-icons | Vue | 80.3 | Both have an icon. | Only Accessibility28Filled has an icon that can show content and draw a picture. Not found in this one: what it is for. |
