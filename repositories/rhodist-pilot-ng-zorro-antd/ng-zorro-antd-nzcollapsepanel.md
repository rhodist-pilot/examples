---
name: NzCollapsePanel
repository: rhodist-pilot/ng-zorro-antd
source: components/collapse/collapse-panel.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 71.81
findings:
  - accessibility tests
  - button name
  - changelog
  - component description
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
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzCollapsePanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCollapsePanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzCollapsePanel"]{0.6364, 1.0000, 0.9048, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 1.0000, 0.2143, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzActive, nzShowArrow, nzExtra, nzHeader, nzExpandedIcon, nzCollapsible, onNzActiveChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 54419 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._
- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzCollapsePanel"] --> u0["NgAntdColorPreset"]
```

**Components built on NzCollapsePanel**

- [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md)

## Similarity

```mermaid
quadrantChart
    title NzCollapsePanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCollapsePanel: [0.93, 0.50] radius: 8, color: #1a7f37
    NgAntdColorPreset: [0.63, 0.44]
    NgAntdColorPicker: [0.61, 0.46]
    AccordionTrigger: [0.43, 0.43]
    NzButton: [0.40, 0.62]
    SubCommand: [0.38, 0.39]
    NzAlert: [0.36, 0.68]
    Nudger: [0.35, 0.73]
    NudgerForm: [0.35, 0.72]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md) | ng-zorro-antd | Angular | 68.2 | Both have a button that can open and close, take focus, be disabled and be pressed. | Not found in either: what it is for. |
| [NgAntdColorPicker](ng-zorro-antd-ngantdcolorpicker.md) | ng-zorro-antd | Angular | 69.3 | Both have a button that can open and close, take focus, be disabled and be pressed. | Not found in either: what it is for. |
| [AccordionTrigger](../rhodist-pilot-bits-ui/bits-ui-accordiontrigger.md) | bits-ui | Svelte | 67.3 | Both have a button that can open and close, take focus, be disabled and be pressed. | Only this one has text that can show content, and has text in a button. Only AccordionTrigger has a button that can respond to keys and show content. Not found in this one: what it is for. |
| [NzButton](ng-zorro-antd-nzbutton.md) | ng-zorro-antd | Angular | 78.8 | Both can appear only sometimes, and have a button that can take focus, be disabled and be pressed. | Only this one has a button that can open and close, and has text that can show content. Only NzButton has a button that can show content. Not found in this one: what it is for. |
| [SubCommand](../rhodist-pilot-bits-ui/docs-subcommand.md) | docs | Svelte | 65.1 | Both can appear only sometimes, have a button that can open and close and be pressed, and have text that can show content. | Only this one has a button that can take focus and be disabled. Only SubCommand has an icon that can draw a picture. Not found in either: what it is for. |
| [NzAlert](ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can open and close and be disabled. Not found in either: what it is for. |
| [Nudger](../rhodist-pilot-spark-android/spark-nudger.md) | spark | Jetpack Compose | 85.4 | Both can take focus, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a button that can open and close. Only Nudger has a button that can carry a label. Not found in either: what it is for. |
| [NudgerForm](../rhodist-pilot-spark-android/spark-nudgerform.md) | spark | Jetpack Compose | 84.7 | Both can take focus, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a button that can open and close. Only NudgerForm has a button that can carry a label. Not found in either: what it is for. |
