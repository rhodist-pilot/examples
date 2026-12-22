---
name: NzSpace
repository: rhodist-pilot/ng-zorro-antd
source: components/space/space.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 68.17
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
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

# NzSpace

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSpace
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSpace"]{1.0000, 0.9600, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 0.0000, 0.3200, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzDirection, nzAlign, nzSplit, nzWrap, nzSize. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 27144 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 5297 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzSpace
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSpace: [0.93, 0.50] radius: 8, color: #1a7f37
    Callout: [0.40, 0.36]
    Menu: [0.40, 0.15]
    NzTreeNode: [0.40, 0.44]
    Src: [0.40, 0.66]
    WaPopup: [0.40, 0.55]
    NzCodeEditor: [0.36, 0.43]
    NzSpin: [0.36, 0.56]
    AccordionDemoTransitions: [0.36, 0.27]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Callout](../rhodist-pilot-bits-ui/docs-callout.md) | docs | Svelte | 59.6 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [Menu](../rhodist-pilot-naive-ui/naive-ui-menu.md) | naive-ui | Vue | 47.3 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzTreeNode](ng-zorro-antd-nztreenode.md) | ng-zorro-antd | Angular | 64.5 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [Src](../vueuc/vueuc-es-overflow-src-index-src.md) | vueuc | Vue | 77.9 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [WaPopup](../rhodist-pilot-webawesome/awesome-me-webawesome-wapopup.md) | @awesome.me/webawesome | Lit | 71.4 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) | ng-zorro-antd | Angular | 63.8 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzSpin](ng-zorro-antd-nzspin.md) | ng-zorro-antd | Angular | 72.0 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [AccordionDemoTransitions](../rhodist-pilot-bits-ui/docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both can appear only sometimes and show content, and have text. | Only this one has room for content. Not found in either: what it is for. |
