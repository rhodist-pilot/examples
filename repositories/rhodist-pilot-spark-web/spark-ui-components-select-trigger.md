---
name: Select.Trigger
repository: rhodist-pilot/spark-web
source: packages/components/src/select/SelectTrigger.tsx
framework: React
written or installed: written
owner: none
score: 76.66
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
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Select.Trigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Select.Trigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Select.Trigger"]{1.0000, 0.8333, 0.5625, 0.7000, 0.1667, 0.9167, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 18967 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, children, className, ref. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `SelectTrigger.tsx:33`: React Hook useEffect has a missing dependency: 'setAriaLabel'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ArrowHorizontalDown"] --> c["Select.Trigger"]
  p1["Icon"] --> c
  c --> u0["A11ySelect"]
```

**Components built on Select.Trigger**

- [A11ySelect](spark-a11yselect.md)

## Similarity

```mermaid
quadrantChart
    title Select.Trigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Select.Trigger: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingDisplay.Stars: [0.55, 0.45]
    RatingDisplayStar: [0.55, 0.40]
    Combobox.ItemIndicator: [0.54, 0.57]
    Dropdown.ItemIndicator: [0.54, 0.56]
    Callout: [0.54, 0.26]
    FormField.StateMessage: [0.54, 0.50]
    Arrow: [0.50, 0.33]
    FloatingLayerArrow: [0.50, 0.24]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RatingDisplay.Stars](spark-ui-components-ratingdisplay-stars.md) | @spark-ui/components | React | 73.5 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only this one has room for content in text. Not found in either: what it is for. |
| [RatingDisplayStar](spark-ui-components-ratingdisplaystar.md) | @spark-ui/components | React | 70.5 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only this one has room for content in text. Not found in either: what it is for. |
| [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md) | @spark-ui/components | React | 80.8 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has an icon. Only Combobox.ItemIndicator has an icon in text. Not found in this one: what it is for. |
| [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md) | @spark-ui/components | React | 80.4 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has an icon. Only Dropdown.ItemIndicator has an icon in text. Not found in this one: what it is for. |
| [Callout](spark-callout.md) | spark | React | 62.3 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only this one has room for content in text. Only Callout has room for content. Not found in either: what it is for. |
| [FormField.StateMessage](spark-ui-components-formfield-statemessage.md) | @spark-ui/components | React | 76.7 | Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only this one has room for content in text. Only FormField.StateMessage has room for content. Not found in this one: what it is for. |
| [Arrow](../rhodist-pilot-bits-ui/bits-ui-arrow.md) | bits-ui | Svelte | 66.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has an icon that can show content. Only Arrow has an icon in text and room for content. Not found in this one: what it is for. |
| [FloatingLayerArrow](../rhodist-pilot-bits-ui/bits-ui-floatinglayerarrow.md) | bits-ui | Svelte | 61.3 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has an icon that can show content. Only FloatingLayerArrow has an icon in text and room for content. Not found in this one: what it is for. |
