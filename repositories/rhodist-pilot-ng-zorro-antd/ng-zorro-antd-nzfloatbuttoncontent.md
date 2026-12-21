---
name: NzFloatButtonContent
repository: rhodist-pilot/ng-zorro-antd
source: components/float-button/float-button-content.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 76.28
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

# NzFloatButtonContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzFloatButtonContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzFloatButtonContent"]{1.0000, 1.0000, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzBadge, nzIcon, nzDescription, nzShape. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 61693 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10749 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-badge"] --> c["NzFloatButtonContent"]
  c --> u0["NzFloatButton"]
```

**Components built on NzFloatButtonContent**

- [NzFloatButton](ng-zorro-antd-nzfloatbutton.md)

## Similarity

```mermaid
quadrantChart
    title NzFloatButtonContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzFloatButtonContent: [0.93, 0.50] radius: 8, color: #1a7f37
    PriceTag: [0.46, 0.43]
    ScrollNumber: [0.46, 0.48]
    Badge: [0.43, 0.55]
    LogLoader: [0.36, 0.25]
    NzBadge: [0.36, 0.44]
    Callout: [0.36, 0.71]
    NzBadgeSup: [0.35, 0.41]
    NzTreeNodeTitle: [0.35, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PriceTag](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both can carry a label and appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [ScrollNumber](../rhodist-pilot-ant-design/antd-scrollnumber.md) | antd | React | 75.1 | Both can carry a label and appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [Badge](../rhodist-pilot-ant-design/antd-badge.md) | antd | React | 79.1 | Both can carry a label and appear only sometimes, and have text that can show content. | Only Badge has room for content in text. Not found in this one: what it is for. |
| [LogLoader](../rhodist-pilot-naive-ui/naive-ui-logloader.md) | naive-ui | Vue | 61.3 | Both can carry a label and appear only sometimes, and have text that can show content. | Only LogLoader has an icon that can draw a picture, and has an icon in an image and room for content in an image. Not found in either: what it is for. |
| [NzBadge](ng-zorro-antd-nzbadge.md) | ng-zorro-antd | Angular | 72.8 | Both can carry a label and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [Callout](../rhodist-pilot-known-components/fixture-feature-vue-scss-callout.md) | @fixture/feature-vue-scss | Vue | 88.6 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has text. Only Callout has a button in a note and room for content in a note. Not found in this one: what it is for. |
| [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) | ng-zorro-antd | Angular | 70.7 | Both can carry a label and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [NzTreeNodeTitle](ng-zorro-antd-nztreenodetitle.md) | ng-zorro-antd | Angular | 74.4 | Both can carry a label and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
