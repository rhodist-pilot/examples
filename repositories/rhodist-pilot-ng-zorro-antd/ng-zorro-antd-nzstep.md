---
name: NzStep
repository: rhodist-pilot/ng-zorro-antd
source: components/steps/step.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 65.48
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - loading state handling
  - null tolerance
  - semantic elements
  - state coverage
  - translatable text
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzStep

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzStep
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzStep"]{0.3333, 1.0000, 0.7250, 0.0000, 0.7692, 0.5952, 0.9167, 1.0000, 0.7500, 0.1875, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzTitle, nzSubtitle, nzDescription, nzDisabled, nzPercentage, nzSize, nzStatus, nzIcon. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 61345 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11097 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzDisabled, nzStatus, nzIcon. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-progress"] --> c["NzStep"]
```

## Similarity

```mermaid
quadrantChart
    title NzStep
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzStep: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.ClearButton: [0.38, 0.77]
    InputGroup.ClearButton: [0.38, 0.78]
    TextareaGroup.ClearButton: [0.38, 0.65]
    NzAlert: [0.36, 0.78]
    NzPageHeader: [0.32, 0.57]
    NzInputWrapper: [0.31, 0.66]
    SandpackConsole · codesandbox/sandpack-react: [0.30, 0.53]
    SandpackConsole · codesandbox/sandpack-react: [0.30, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Combobox.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both can take focus, be pressed and appear only sometimes, and have text that can show content. | Only Combobox.ClearButton has an icon that can show content. Not found in this one: what it is for. |
| [InputGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-inputgroup-clearbutton.md) | @spark-ui/components | React | 82.4 | Both can take focus, be pressed and appear only sometimes, and have text that can show content. | Only InputGroup.ClearButton has an icon that can show content. Not found in this one: what it is for. |
| [TextareaGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-textareagroup-clearbutton.md) | @spark-ui/components | React | 74.7 | Both can take focus, be pressed and appear only sometimes, and have text that can show content. | Only TextareaGroup.ClearButton has an icon that can show content. Not found in this one: what it is for. |
| [NzAlert](ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both can take focus, be pressed and appear only sometimes, and have text that can show content. | Only this one has an icon that can draw a picture. Not found in either: what it is for. |
| [NzPageHeader](ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both can take focus, be pressed and appear only sometimes, and have text that can show content. | Only this one has an icon that can draw a picture. Not found in either: what it is for. |
| [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) | ng-zorro-antd | Angular | 75.1 | Both can take focus, be pressed and appear only sometimes, and have text that can show content. | Only this one has an icon that can draw a picture. Only NzInputWrapper has a button that can show content, and has a button in text and room for content in a button. Not found in either: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both can be pressed and appear only sometimes, and have text that can show content. | Only this one can take focus, and has an icon that can draw a picture. Not found in either: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both can be pressed and appear only sometimes, and have text that can show content. | Only this one can take focus, and has an icon that can draw a picture. Not found in either: what it is for. |
