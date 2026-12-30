---
name: NgAntdColorPreset
repository: rhodist-pilot/ng-zorro-antd
source: components/color-picker/src/ng-antd-color-preset.component.ts
framework: Angular
written or installed: written
owner: none
score: 68.19
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - pluralization
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NgAntdColorPreset

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NgAntdColorPreset
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NgAntdColorPreset"]{1.0000, 0.8571, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 0.0000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: presets, value, onPresetSelect. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 62.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 37.7 KB of code from outside its repository, mostly from @ctrl/tinycolor. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 10.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ng-antd-color-block"] --> c["NgAntdColorPreset"]
  p1["nz-collapse"] --> c
  p2["nz-collapse-panel"] --> c
  c --> u0["NgAntdColorPicker"]
```

**Components built on NgAntdColorPreset**

- [NgAntdColorPicker](ng-zorro-antd-ngantdcolorpicker.md)

## Similarity

```mermaid
quadrantChart
    title NgAntdColorPreset
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NgAntdColorPreset: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCollapsePanel: [0.63, 0.56]
    NgAntdColorPicker: [0.58, 0.52]
    AccordionTrigger: [0.41, 0.49]
    NzButton: [0.38, 0.68]
    SubCommand: [0.36, 0.45]
    WaAccordionItem: [0.36, 0.65]
    NzAlert: [0.34, 0.74]
    Combobox.ClearButton: [0.33, 0.72]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) | ng-zorro-antd | Angular | 71.8 | Both have a button that can open and close, take focus, be disabled and be pressed. | Not found in either: what it is for. |
| [NgAntdColorPicker](ng-zorro-antd-ngantdcolorpicker.md) | ng-zorro-antd | Angular | 69.3 | Both have a button that can open and close, take focus, be disabled and be pressed. | Not found in either: what it is for. |
| [AccordionTrigger](../rhodist-pilot-bits-ui/bits-ui-accordiontrigger.md) | bits-ui | Svelte | 67.3 | Both have a button that can open and close, take focus, be disabled and be pressed. | Only this one has text that can show content, and has text in a button. Only AccordionTrigger has a button that can respond to keys and show content. Not found in this one: what it is for. |
| [NzButton](ng-zorro-antd-nzbutton.md) | ng-zorro-antd | Angular | 78.8 | Both can appear only sometimes, and have a button that can take focus, be disabled and be pressed. | Only this one has a button that can open and close, and has text that can show content. Only NzButton has a button that can show content. Not found in this one: what it is for. |
| [SubCommand](../rhodist-pilot-bits-ui/docs-subcommand.md) | docs | Svelte | 65.1 | Both can appear only sometimes, have a button that can open and close and be pressed, and have text that can show content. | Only this one has a button that can take focus and be disabled. Only SubCommand has an icon that can draw a picture. Not found in either: what it is for. |
| [WaAccordionItem](../rhodist-pilot-webawesome/awesome-me-webawesome-waaccordionitem.md) | @awesome.me/webawesome | Lit | 77.2 | Both have a button that can open and close, take focus, be disabled and be pressed. | Only WaAccordionItem has a region that can carry a label and show content, and has a button that can control another part. Not found in this one: what it is for. |
| [NzAlert](ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can open and close and be disabled. Not found in either: what it is for. |
| [Combobox.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can open and close and be disabled. Only Combobox.ClearButton has an icon that can show content and draw a picture. Not found in this one: what it is for. |
