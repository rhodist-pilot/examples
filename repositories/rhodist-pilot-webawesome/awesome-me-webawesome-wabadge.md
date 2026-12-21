---
name: WaBadge
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/badge/badge.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 75.9
findings:
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - no known vulnerabilities
  - semantic elements
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# WaBadge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaBadge
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaBadge"]{0.6667, 1.0000, 1.0000, 0.2857, 0.7000, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 15760 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaBadge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaBadge: [0.93, 0.50] radius: 8, color: #1a7f37
    Toast: [0.62, 0.53]
    BadgeItem: [0.41, 0.54]
    Avatar.OnlineBadge: [0.40, 0.59]
    Badge: [0.39, 0.55]
    ComboboxEmpty: [0.39, 0.68]
    ComboboxStatus: [0.39, 0.68]
    FilterDropdownEmpty: [0.39, 0.39]
    MenuEmpty: [0.39, 0.68]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Toast](../rhodist-pilot-known-components/fixture-feature-markdown-outliers-toast.md) | @fixture/feature-markdown-outliers | React | 77.5 | Both are statuses. Both have a status that can show content, and have room for content in a status. | Only this one has text that can show content, and has room for content in text. |
| [BadgeItem](../rhodist-pilot-spark-web/spark-ui-components-badgeitem.md) | @spark-ui/components | React | 78.0 | Both are statuses. Both have a status that can show content. | Only this one has text that can show content, and has room for content in a status and room for content in text. Only BadgeItem has a status that can carry a label. |
| [Avatar.OnlineBadge](../rhodist-pilot-spark-web/spark-ui-components-avatar-onlinebadge.md) | @spark-ui/components | React | 81.5 | Both are statuses. Both have a status that can show content. | Only this one has text that can show content, and has room for content in a status and room for content in text. Only Avatar.OnlineBadge can appear only sometimes, and has a status that can carry a label. |
| [Badge](../rhodist-pilot-spark-web/spark-ui-components-badge.md) | @spark-ui/components | React | 78.9 | Both are statuses. Both have a status that can show content. | Only this one has text that can show content, and has room for content in a status and room for content in text. Only Badge can appear only sometimes, has a status that can carry a label, and has room for content. |
| [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one has text that can show content, and has room for content in a status and room for content in text. Only ComboboxEmpty has a status that can announce changes. |
| [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one has text that can show content, and has room for content in a status and room for content in text. Only ComboboxStatus has a status that can announce changes. |
| [FilterDropdownEmpty](../mui-base-ui/base-ui-react-filterdropdownempty.md) | @base-ui/react | React | 69.5 | Both are statuses. Both have a status that can show content. | Only this one has text that can show content, and has room for content in a status and room for content in text. Only FilterDropdownEmpty has a status that can announce changes. |
| [MenuEmpty](../mui-base-ui/base-ui-react-menuempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one has text that can show content, and has room for content in a status and room for content in text. Only MenuEmpty has a status that can announce changes. |
