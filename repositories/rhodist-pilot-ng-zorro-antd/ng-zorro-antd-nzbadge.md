---
name: NzBadge
repository: rhodist-pilot/ng-zorro-antd
source: components/badge/badge.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 72.81
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzBadge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzBadge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzBadge"]{1.0000, 0.7400, 0.0000, 0.4800, 0.5952, 0.8917, 1.0000, 1.0000, 0.6154, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzShowZero, nzShowDot, nzStandalone, nzDot, nzOverflowCount, nzColor, nzStyle, nzText, nzTitle, nzStatus, nzCount, nzOffset, nzSize. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 43004 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7471 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzShowZero, nzShowDot, nzStandalone, nzDot. _Effort: medium._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `badge.component.ts:96`: Empty fallbacks in spreads are unnecessary

### Impact

```mermaid
flowchart LR
  p0["nz-badge-sup"] --> c["NzBadge"]
  c --> u0["NzFloatButtonContent"]
```

**Components built on NzBadge**

- [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md)

## Similarity

```mermaid
quadrantChart
    title NzBadge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzBadge: [0.93, 0.50] radius: 8, color: #1a7f37
    PriceTag: [0.44, 0.49]
    ScrollNumber: [0.44, 0.54]
    Badge: [0.42, 0.61]
    NzFloatButtonContent: [0.36, 0.56]
    LogLoader: [0.36, 0.31]
    Callout: [0.36, 0.76]
    NzBadgeSup: [0.35, 0.46]
    NzTreeNodeTitle: [0.35, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PriceTag](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has room for content. Not found in this one: what it is for. |
| [ScrollNumber](../rhodist-pilot-ant-design/antd-scrollnumber.md) | antd | React | 75.1 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has room for content. Not found in this one: what it is for. |
| [Badge](../rhodist-pilot-ant-design/antd-badge.md) | antd | React | 79.1 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has room for content. Only Badge has room for content in text. Not found in this one: what it is for. |
| [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) | ng-zorro-antd | Angular | 76.3 | Both can carry a label and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [LogLoader](../rhodist-pilot-naive-ui/naive-ui-logloader.md) | naive-ui | Vue | 61.3 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has room for content. Only LogLoader has an icon that can draw a picture, and has an icon in an image and room for content in an image. Not found in either: what it is for. |
| [Callout](../rhodist-pilot-known-components/fixture-feature-vue-scss-callout.md) | @fixture/feature-vue-scss | Vue | 88.6 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has text and room for content. Only Callout has a button in a note and room for content in a note. Not found in this one: what it is for. |
| [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) | ng-zorro-antd | Angular | 70.7 | Both can carry a label and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [NzTreeNodeTitle](ng-zorro-antd-nztreenodetitle.md) | ng-zorro-antd | Angular | 74.4 | Both can carry a label and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
