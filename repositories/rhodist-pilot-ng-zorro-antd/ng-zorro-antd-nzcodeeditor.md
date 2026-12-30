---
name: NzCodeEditor
repository: rhodist-pilot/ng-zorro-antd
source: components/code-editor/code-editor.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 63.8
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - interaction tests
  - loading state handling
  - null tolerance
  - ssr compatibility
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzCodeEditor

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCodeEditor
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzCodeEditor"]{1.0000, 0.8016, 0.0000, 0.3077, 0.5952, 0.9167, 1.0000, 0.3572, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzEditorMode, nzOriginalText, nzLoading, nzFullControl, nzToolkit, nzEditorOption, onNzEditorInitialized. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 6.7 MB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 827.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: nzOriginalText, nzLoading, nzFullControl. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-spin"] --> c["NzCodeEditor"]
```

## Similarity

```mermaid
quadrantChart
    title NzCodeEditor
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCodeEditor: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSpin: [0.41, 0.64]
    Callout: [0.36, 0.48]
    Menu: [0.36, 0.23]
    NzSpace: [0.36, 0.57]
    NzTreeNode: [0.36, 0.51]
    Src: [0.36, 0.74]
    WaPopup: [0.36, 0.63]
    AccordionDemoTransitions: [0.33, 0.34]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzSpin](ng-zorro-antd-nzspin.md) | ng-zorro-antd | Angular | 72.0 | Both can appear only sometimes, and have text and room for content. | Not found in either: what it is for. |
| [Callout](../rhodist-pilot-bits-ui/docs-callout.md) | docs | Svelte | 62.6 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [Menu](../rhodist-pilot-naive-ui/naive-ui-menu.md) | naive-ui | Vue | 47.3 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzSpace](ng-zorro-antd-nzspace.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzTreeNode](ng-zorro-antd-nztreenode.md) | ng-zorro-antd | Angular | 64.5 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [Src](../vueuc/vueuc-es-overflow-src-index-src.md) | vueuc | Vue | 77.9 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [WaPopup](../rhodist-pilot-webawesome/awesome-me-webawesome-wapopup.md) | @awesome.me/webawesome | Lit | 71.4 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [AccordionDemoTransitions](../rhodist-pilot-bits-ui/docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both can appear only sometimes and show content, and have text. | Only this one has room for content. Not found in either: what it is for. |
