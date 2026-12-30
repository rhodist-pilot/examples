---
name: Badge
repository: rhodist-pilot/spark-web
source: packages/components/src/badge/Badge.tsx
framework: React
written or installed: written
owner: none
score: 78.94
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Avatar.OnlineBadge
  - BadgeItem
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Badge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Badge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Badge"]{1.0000, 0.8333, 0.7125, 0.7400, 0.1667, 0.9167, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BadgeItem"] --> c["Badge"]
  c --> u0["A11yBadge"]
```

**Components built on Badge**

- [A11yBadge](spark-a11ybadge.md)

## Similarity

```mermaid
quadrantChart
    title Badge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Badge: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar.OnlineBadge: [0.83, 0.56]
    BadgeItem: [0.79, 0.54]
    Toast: [0.44, 0.48]
    Slider.Value: [0.42, 0.44]
    WaRandomContent: [0.42, 0.36]
    Banner: [0.42, 0.58]
    ComboboxEmpty: [0.40, 0.63]
    ComboboxStatus: [0.40, 0.63]
```

The most similar is Avatar.OnlineBadge. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Avatar.OnlineBadge](spark-ui-components-avatar-onlinebadge.md) | @spark-ui/components | React | 82.3 | Both are statuses. Both can appear only sometimes, and have a status that can carry a label and show content. | Only this one has room for content. |
| [BadgeItem](spark-ui-components-badgeitem.md) | @spark-ui/components | React | 81.4 | Both are statuses. Both have a status that can carry a label and show content. | Only this one can appear only sometimes, and has room for content. |
| [Toast](../rhodist-pilot-known-components/fixture-feature-markdown-outliers-toast.md) | @fixture/feature-markdown-outliers | React | 77.5 | Both are statuses. Both have a status that can show content. | Only this one can appear only sometimes, has a status that can carry a label, and has room for content. Only Toast has room for content in a status. |
| [Slider.Value](spark-ui-components-slider-value.md) | @spark-ui/components | React | 75.3 | Both are statuses. Both have a status that can show content, and have room for content. | Only this one can appear only sometimes, and has a status that can carry a label. Only Slider.Value has a status that can announce changes. |
| [WaRandomContent](../rhodist-pilot-webawesome/awesome-me-webawesome-warandomcontent.md) | @awesome.me/webawesome | Lit | 70.6 | Both are statuses. Both have a status that can show content, and have room for content. | Only this one can appear only sometimes, and has a status that can carry a label. Only WaRandomContent has a status that can announce changes. |
| [Banner](../rhodist-pilot-known-components/fixture-feature-rhodist-ignore-banner.md) | @fixture/feature-rhodist-ignore | Vue | 83.5 | Both are statuses. Both can appear only sometimes and show content, and have a status that can carry a label. | Only this one has a status that can show content, and has room for content. Only Banner has a button that can carry a label and be pressed, and has text that can show content. |
| [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one can appear only sometimes, has a status that can carry a label, and has room for content. Only ComboboxEmpty has a status that can announce changes. |
| [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one can appear only sometimes, has a status that can carry a label, and has room for content. Only ComboboxStatus has a status that can announce changes. |
