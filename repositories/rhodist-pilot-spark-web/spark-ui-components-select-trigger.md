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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 19.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: aria-label, children, className, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `SelectTrigger.tsx:33`: React Hook useEffect has a missing dependency: 'setAriaLabel'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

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
