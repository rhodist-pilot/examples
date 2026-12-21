---
name: NzTabCloseButton
repository: rhodist-pilot/ng-zorro-antd
source: components/tabs/tab-close-button.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 78.84
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NzTabCloseButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTabCloseButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTabCloseButton"]{1.0000, 1.0000, 1.0000, 0.0000, 0.4800, 0.5952, 0.9167, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: closeIcon. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 35350 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6908 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzTabCloseButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTabCloseButton: [0.93, 0.50] radius: 8, color: #1a7f37
    WaQrCode: [0.25, 0.41]
    WaSpinner: [0.25, 0.35]
    Sparkline: [0.24, 0.48]
    SandpackCodeEditor · codesandbox/sandpack-react: [0.21, 0.32]
    SandpackCodeEditor · codesandbox/sandpack-react: [0.21, 0.32]
    SandpackCodeViewer · codesandbox/sandpack-react: [0.21, 0.26]
    SandpackCodeViewer · codesandbox/sandpack-react: [0.21, 0.26]
    DragHandle: [0.19, 0.33]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaQrCode](../rhodist-pilot-webawesome/awesome-me-webawesome-waqrcode.md) | @awesome.me/webawesome | Lit | 73.2 | Both can carry a label. | Only WaQrCode has text in an image. Not found in this one: what it is for. |
| [WaSpinner](../rhodist-pilot-webawesome/awesome-me-webawesome-waspinner.md) | @awesome.me/webawesome | Lit | 69.7 | Both can carry a label. | Not found in this one: what it is for. |
| [Sparkline](../vendor-chart-kit/vendor-chart-kit-sparkline.md) | @vendor/chart-kit | React | 77.9 | Both can carry a label. | Only Sparkline can show content. Not found in this one: what it is for. |
| [SandpackCodeEditor · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both can carry a label. | Only SandpackCodeEditor · @codesandbox/sandpack-react can appear only sometimes. Not found in this one: what it is for. |
| [SandpackCodeEditor · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both can carry a label. | Only SandpackCodeEditor · @codesandbox/sandpack-react can appear only sometimes. Not found in this one: what it is for. |
| [SandpackCodeViewer · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeviewer.md) | @codesandbox/sandpack-react | React | 64.5 | Both can carry a label. | Only SandpackCodeViewer · @codesandbox/sandpack-react can appear only sometimes. Not found in this one: what it is for. |
| [SandpackCodeViewer · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeviewer.md) | @codesandbox/sandpack-react | React | 64.5 | Both can carry a label. | Only SandpackCodeViewer · @codesandbox/sandpack-react can appear only sometimes. Not found in this one: what it is for. |
| [DragHandle](../compose-material3/material3-draghandle.md) | material3 | Jetpack Compose | 68.5 | Both can carry a label. | Not found in either: what it is for. |
