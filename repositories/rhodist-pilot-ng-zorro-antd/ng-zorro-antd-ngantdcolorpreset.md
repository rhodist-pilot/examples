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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: presets, value, onPresetSelect. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 62054 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 37.7 KB of code from outside its repository, most of it from @ctrl/tinycolor. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10741 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
