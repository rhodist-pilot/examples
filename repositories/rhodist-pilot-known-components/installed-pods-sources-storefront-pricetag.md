---
name: PriceTag
repository: rhodist-pilot/known-components
source: installed-pods/Sources/Storefront/PriceTag.swift
framework: UIKit
written or installed: written
owner: none
score: 66
findings:
  - changelog
  - edge case coverage
  - few hardcoded values
  - state coverage
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - tree shakability
  - typography tokens
  - usage examples
  - usage guidance
very similar components: none
component version: unknown
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# PriceTag

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PriceTag
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PriceTag"]{0.6291, 1.0000, 0.5000, 0.0000, 0.5000, 1.0000, 1.0000, 0.5000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Design Token Compliance

- **Typography tokens.** Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title PriceTag
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PriceTag · rhodist-pilot/known-components: [0.93, 0.50] radius: 8, color: #1a7f37
    PriceTag · fixture/installed-storefront: [0.39, 0.60]
    ScrollNumber: [0.39, 0.65]
    Badge · antd: [0.37, 0.72]
    Badge · AcmeKit: [0.36, 0.82]
    Callout: [0.35, 0.88]
    LogLoader: [0.34, 0.42]
    NzBadge: [0.29, 0.61]
    NzBadgeSup: [0.29, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PriceTag · @fixture/installed-storefront](fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both can carry a label, and have text that can show content. | Only PriceTag · @fixture/installed-storefront can appear only sometimes. Not found in this one: what it is for. |
| [ScrollNumber](../rhodist-pilot-ant-design/antd-scrollnumber.md) | antd | React | 75.1 | Both can carry a label, and have text that can show content. | Only ScrollNumber can appear only sometimes. Not found in this one: what it is for. |
| [Badge · antd](../rhodist-pilot-ant-design/antd-badge.md) | antd | React | 79.1 | Both can carry a label, and have text that can show content. | Only Badge · antd can appear only sometimes, and has room for content in text. Not found in this one: what it is for. |
| [Badge · AcmeKit](../acmekit/sources-badge.md) | AcmeKit | UIKit | 85.3 | Both can carry a label, and have text that can show content. | Not found in either: what it is for. |
| [Callout](fixture-feature-vue-scss-callout.md) | @fixture/feature-vue-scss | Vue | 88.6 | Both can carry a label, and have text that can show content. | Only Callout can appear only sometimes, and has a button in a note and room for content in a note. Not found in this one: what it is for. |
| [LogLoader](../rhodist-pilot-naive-ui/naive-ui-logloader.md) | naive-ui | Vue | 61.3 | Both can carry a label, and have text that can show content. | Only LogLoader can appear only sometimes, has an icon that can draw a picture, and has an icon in an image. Not found in either: what it is for. |
| [NzBadge](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbadge.md) | ng-zorro-antd | Angular | 72.8 | Both can carry a label, and have text that can show content. | Only NzBadge can appear only sometimes. Not found in either: what it is for. |
| [NzBadgeSup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbadgesup.md) | ng-zorro-antd | Angular | 70.7 | Both can carry a label, and have text that can show content. | Only NzBadgeSup can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
