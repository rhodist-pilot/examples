---
name: NzTypography
repository: rhodist-pilot/ng-zorro-antd
source: components/typography/typography.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 72.58
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - small files
  - ssr compatibility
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
rhodist version: source-42e1f44fabbe
---

# NzTypography

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTypography
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTypography"]{1.0000, 1.0000, 0.7146, 0.0000, 0.7692, 0.5952, 0.9122, 1.0000, 0.0000, 0.3611, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzCopyable, nzEditable, nzDisabled, nzExpandable, nzEllipsis, nzCopyTooltips, nzCopyIcons, nzEditTooltip, nzEditIcon, nzContent, nzEllipsisRows, nzType, nzCopyText, nzSuffix, onNzContentChange, onNzCopy, onNzExpandChange, onNzOnEllipsis. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 260020 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 39562 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 35.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### API Design

- **Input count.** The component takes 18 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzCopyable, nzEditable, nzDisabled, nzExpandable, nzEllipsis. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 9 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 316 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-text-copy"] --> c["NzTypography"]
  p1["nz-text-edit"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzTypography
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTypography: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTextEdit: [0.55, 0.45]
    Example: [0.30, 0.11]
    Home · playground-react: [0.30, 0.17]
    Home · playground-react: [0.29, 0.05]
    AppearExample: [0.28, 0.17]
    SandpackConsole · codesandbox/sandpack-react: [0.28, 0.41]
    SandpackConsole · codesandbox/sandpack-react: [0.28, 0.41]
    ChipSuggestion: [0.27, 0.09]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTextEdit](ng-zorro-antd-nztextedit.md) | ng-zorro-antd | Angular | 69.7 | Both can appear only sometimes, have a text field that can react to focus, and have a button that can be pressed. | Only this one can show content, and has text and room for content. Not found in this one: what it is for. |
| [Example](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) | playground-react | React | 49.3 | Both can react to focus and appear only sometimes, and have a button that can be pressed. | Only this one has a text field that can react to focus. Only Example can appear elsewhere on the page, and has a button that can react to focus. Not found in either: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) | playground-react | React | 52.7 | Both can react to focus and appear only sometimes, and have a button that can be pressed. | Only this one has a text field that can react to focus. Only Home · playground-react can appear elsewhere on the page, and has a button that can react to focus. Not found in either: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) | playground-react | React | 45.5 | Both can react to focus and appear only sometimes, have a button that can be pressed, and have a text field. | Only this one has a text field that can react to focus. Only Home · playground-react can appear elsewhere on the page, has a button that can react to focus, and has text that can be hidden. Not found in this one: what it is for. |
| [AppearExample](../rhodist-pilot-headlessui/playground-react-appearexample.md) | playground-react | React | 52.7 | Both can appear only sometimes, have a button that can be pressed, and have text. | Only this one has a text field that can react to focus. Not found in either: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both can appear only sometimes, have a button that can be pressed, and have text. | Only this one has a text field that can react to focus. Not found in either: what it is for. |
| [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both can appear only sometimes, have a button that can be pressed, and have text. | Only this one has a text field that can react to focus. Not found in either: what it is for. |
| [ChipSuggestion](../rhodist-pilot-spark-android/spark-catalog-chipsuggestion.md) | spark-catalog | Jetpack Compose | 48.2 | Both have a text field that can react to focus, and have a button that can be pressed. | Only this one can appear only sometimes and show content, and has room for content. Only ChipSuggestion has a text field that can change a value and hold a value, and has an image that can show an image or media. Not found in this one: what it is for. |
