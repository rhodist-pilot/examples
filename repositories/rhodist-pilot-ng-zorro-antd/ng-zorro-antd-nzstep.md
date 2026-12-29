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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzTitle, nzSubtitle, nzDescription, nzDisabled, nzPercentage, nzSize, nzStatus, nzIcon. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 61.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzDisabled, nzStatus, nzIcon. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
