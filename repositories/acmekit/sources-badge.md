---
name: Badge
repository: AcmeKit
source: Sources/Badge.swift
framework: UIKit
written or installed: installed
owner: none
score: 85.31
findings:
  - border tokens
  - few hardcoded values
  - style overrides
  - text overflow handling
  - theme compatibility
  - tree shakability
very similar components: none
component version: unknown
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Badge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Badge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Badge"]{0.8157, 1.0000, 1.0000, 0.5000, 1.0000, 1.0000, 0.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Badge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Badge · AcmeKit: [0.93, 0.50] radius: 8, color: #1a7f37
    PriceTag · fixture/installed-storefront: [0.39, 0.28]
    ScrollNumber: [0.39, 0.33]
    Badge · antd: [0.37, 0.40]
    PriceTag · rhodist-pilot/known-components: [0.36, 0.18]
    Callout: [0.35, 0.56]
    LogLoader: [0.34, 0.10]
    NzBadge: [0.29, 0.29]
    NzBadgeSup: [0.29, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PriceTag · @fixture/installed-storefront](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both can carry a label, and have text that can show content. | Only PriceTag · @fixture/installed-storefront can appear only sometimes. Not found in this one: what it is for. |
| [ScrollNumber](../rhodist-pilot-ant-design/antd-scrollnumber.md) | antd | React | 75.1 | Both can carry a label, and have text that can show content. | Only ScrollNumber can appear only sometimes. Not found in this one: what it is for. |
| [Badge · antd](../rhodist-pilot-ant-design/antd-badge.md) | antd | React | 79.1 | Both can carry a label, and have text that can show content. | Only Badge · antd can appear only sometimes, and has room for content in text. Not found in this one: what it is for. |
| [PriceTag · rhodist-pilot/known-components](../rhodist-pilot-known-components/installed-pods-sources-storefront-pricetag.md) | rhodist-pilot/known-components | UIKit | 66.0 | Both can carry a label, and have text that can show content. | Not found in either: what it is for. |
| [Callout](../rhodist-pilot-known-components/fixture-feature-vue-scss-callout.md) | @fixture/feature-vue-scss | Vue | 88.6 | Both can carry a label, and have text that can show content. | Only Callout can appear only sometimes, and has a button in a note and room for content in a note. Not found in this one: what it is for. |
| [LogLoader](../rhodist-pilot-naive-ui/naive-ui-logloader.md) | naive-ui | Vue | 61.3 | Both can carry a label, and have text that can show content. | Only LogLoader can appear only sometimes, has an icon that can draw a picture, and has an icon in an image. Not found in either: what it is for. |
| [NzBadge](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbadge.md) | ng-zorro-antd | Angular | 72.8 | Both can carry a label, and have text that can show content. | Only NzBadge can appear only sometimes. Not found in either: what it is for. |
| [NzBadgeSup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbadgesup.md) | ng-zorro-antd | Angular | 70.7 | Both can carry a label, and have text that can show content. | Only NzBadgeSup can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
