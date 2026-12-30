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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Design Token Compliance

- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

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
