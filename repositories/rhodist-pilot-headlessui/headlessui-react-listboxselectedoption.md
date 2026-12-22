---
name: ListboxSelectedOption
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/components/listbox/listbox.tsx
framework: React
written or installed: written
owner: none
score: 71.68
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.2.10
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ListboxSelectedOption

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ListboxSelectedOption
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ListboxSelectedOption"]{1.0000, 0.7222, 0.0714, 0.7800, 0.8572, 0.5789, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, children, refName, options, placeholder. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 38. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 856 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `listbox.tsx:202`: React Hook useCallback has missing dependencies: 'data.mode', and 'compare'
  - `listbox.tsx:604`: React Hook useCallback has a missing dependency: 'data'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: options (slot), placeholder (slot). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 133672 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 19216 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 304.2 KB of code from outside its repository, most of it from @floating-ui/react, @react-aria/interactions, @floating-ui/core. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Fragment"] --> c["ListboxSelectedOption"]
  p1["SelectedOptionContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ListboxSelectedOption
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ListboxSelectedOption: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonImageView: [0.34, 0.69]
    CdkStep: [0.34, 0.65]
    ConfigProvider: [0.34, 0.33]
    Frozen: [0.34, 0.48]
    NzCardTab: [0.34, 0.56]
    NzDescriptionsItem: [0.34, 0.55]
    NzListItemAction: [0.34, 0.48]
    NzOption: [0.34, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonImageView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonimageview.md) | SparkComponentButton | SwiftUI | 83.1 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [CdkStep](../angular-components/angular-cdk-cdkstep.md) | @angular/cdk | Angular | 80.4 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [ConfigProvider](../rhodist-pilot-naive-ui/naive-ui-configprovider.md) | naive-ui | Vue | 61.5 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [Frozen](headlessui-react-frozen.md) | @headlessui/react | React | 70.7 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzCardTab](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcardtab.md) | ng-zorro-antd | Angular | 75.3 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzDescriptionsItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdescriptionsitem.md) | ng-zorro-antd | Angular | 74.4 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzListItemAction](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemaction.md) | ng-zorro-antd | Angular | 70.6 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzOption](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzoption.md) | ng-zorro-antd | Angular | 70.6 | Both can appear only sometimes, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
