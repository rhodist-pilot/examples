---
name: Select.Value
repository: rhodist-pilot/spark-web
source: packages/components/src/select/SelectValue.tsx
framework: React
written or installed: written
owner: none
score: 81.69
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Select.Value

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Select.Value
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Select.Value"]{1.0000, 1.0000, 0.8333, 0.6250, 0.7000, 0.1667, 1.0000, 0.8819, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 17864 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className, ref. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Select.Value"] --> u0["A11ySelect"]
```

**Components built on Select.Value**

- [A11ySelect](spark-a11yselect.md)

## Similarity

```mermaid
quadrantChart
    title Select.Value
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Select.Value: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorIndicator: [0.57, 0.21]
    DataAttrsValueContentMobile: [0.57, 0.14]
    Divider.Content: [0.57, 0.47]
    PropsTypeContentMobile: [0.57, 0.08]
    RatingDisplay.Count: [0.57, 0.43]
    RatingDisplay.Value: [0.57, 0.47]
    AvatarFallback: [0.54, 0.14]
    CheckboxGroupLabel: [0.54, 0.14]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorIndicator](../rhodist-pilot-naive-ui/naive-ui-colorindicator.md) | naive-ui | Vue | 64.0 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [DataAttrsValueContentMobile](../rhodist-pilot-bits-ui/docs-dataattrsvaluecontentmobile.md) | docs | Svelte | 59.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [Divider.Content](spark-ui-components-divider-content.md) | @spark-ui/components | React | 80.1 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [PropsTypeContentMobile](../rhodist-pilot-bits-ui/docs-propstypecontentmobile.md) | docs | Svelte | 56.3 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
| [RatingDisplay.Count](spark-ui-components-ratingdisplay-count.md) | @spark-ui/components | React | 77.5 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [RatingDisplay.Value](spark-ui-components-ratingdisplay-value.md) | @spark-ui/components | React | 79.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [AvatarFallback](../rhodist-pilot-bits-ui/bits-ui-avatarfallback.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only AvatarFallback has room for content. Not found in either: what it is for. |
| [CheckboxGroupLabel](../rhodist-pilot-bits-ui/bits-ui-checkboxgrouplabel.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only CheckboxGroupLabel has room for content. Not found in either: what it is for. |
