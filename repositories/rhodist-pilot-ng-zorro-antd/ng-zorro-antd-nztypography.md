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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzCopyable, nzEditable, nzDisabled, nzExpandable, nzEllipsis, nzCopyTooltips, nzCopyIcons, nzEditTooltip, nzEditIcon, nzContent, nzEllipsisRows, nzType, nzCopyText, nzSuffix, onNzContentChange, onNzCopy, onNzExpandChange, onNzOnEllipsis. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 260.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 39.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 35.8 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **Input count.** The component takes 18 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzCopyable, nzEditable, nzDisabled, nzExpandable, nzEllipsis. Add a type to each one. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 9 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 316 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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
