---
name: Frozen
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/internal/frozen.tsx
framework: React
written or installed: written
owner: none
score: 70.73
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.2.10
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Frozen

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Frozen
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Frozen"]{1.0000, 1.0000, 0.0714, 0.0000, 0.8572, 1.0000, 1.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, freeze. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["Frozen"] --> u0["ComboboxOptions"]
```

**Components built on Frozen**

- [ComboboxOptions](headlessui-react-comboboxoptions.md)

## Similarity

```mermaid
quadrantChart
    title Frozen
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Frozen: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonImageView: [0.34, 0.71]
    CdkStep: [0.34, 0.66]
    ConfigProvider: [0.34, 0.35]
    ListboxSelectedOption: [0.34, 0.52]
    NzCardTab: [0.34, 0.58]
    NzDescriptionsItem: [0.34, 0.56]
    NzListItemAction: [0.34, 0.50]
    NzOption: [0.34, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonImageView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonimageview.md) | SparkComponentButton | SwiftUI | 83.1 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [CdkStep](../angular-components/angular-cdk-cdkstep.md) | @angular/cdk | Angular | 80.4 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [ConfigProvider](../rhodist-pilot-naive-ui/naive-ui-configprovider.md) | naive-ui | Vue | 61.5 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [ListboxSelectedOption](headlessui-react-listboxselectedoption.md) | @headlessui/react | React | 71.7 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzCardTab](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcardtab.md) | ng-zorro-antd | Angular | 75.3 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzDescriptionsItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdescriptionsitem.md) | ng-zorro-antd | Angular | 74.4 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzListItemAction](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemaction.md) | ng-zorro-antd | Angular | 70.6 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzOption](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzoption.md) | ng-zorro-antd | Angular | 70.6 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
