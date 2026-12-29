---
name: Dropdown.ItemIndicator
repository: rhodist-pilot/spark-web
source: packages/components/src/dropdown/DropdownItemIndicator.tsx
framework: React
written or installed: written
owner: none
score: 80.36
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
  - Combobox.ItemIndicator
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Dropdown.ItemIndicator

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dropdown.ItemIndicator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Dropdown.ItemIndicator"]{1.0000, 1.0000, 0.8333, 0.5625, 0.7000, 0.1667, 0.9167, 0.8819, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 53.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 6.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, className, label, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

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

### Impact

```mermaid
flowchart LR
  p0["Check"] --> c["Dropdown.ItemIndicator"]
  p1["Icon"] --> c
  c --> u0["DropdownMultipleField"]
```

**Components built on Dropdown.ItemIndicator**

- [DropdownMultipleField](spark-dropdownmultiplefield.md)

## Similarity

```mermaid
quadrantChart
    title Dropdown.ItemIndicator
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dropdown.ItemIndicator: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.ItemIndicator: [0.77, 0.51]
    Arrow: [0.68, 0.26]
    FloatingLayerArrow: [0.68, 0.18]
    MenuArrow: [0.68, 0.27]
    PopoverArrow: [0.68, 0.27]
    TooltipArrow: [0.68, 0.27]
    FormField.StateMessage: [0.66, 0.44]
    Checkbox: [0.62, 0.51]
```

The most similar is Combobox.ItemIndicator. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md) | @spark-ui/components | React | 80.8 | Both are text. Both can appear only sometimes, have text that can show content, and have an icon in text. | — |
| [Arrow](../rhodist-pilot-bits-ui/bits-ui-arrow.md) | bits-ui | Svelte | 66.2 | Both are text. Both can appear only sometimes, have text that can show content, and have an icon in text and room for content in text. | Only this one has an icon that can show content. Only Arrow has room for content. |
| [FloatingLayerArrow](../rhodist-pilot-bits-ui/bits-ui-floatinglayerarrow.md) | bits-ui | Svelte | 61.3 | Both are text. Both can appear only sometimes, have text that can show content, and have an icon in text and room for content in text. | Only this one has an icon that can show content. Only FloatingLayerArrow has room for content. |
| [MenuArrow](../rhodist-pilot-bits-ui/bits-ui-menuarrow.md) | bits-ui | Svelte | 66.3 | Both are text. Both can appear only sometimes, have text that can show content, and have an icon in text and room for content in text. | Only this one has an icon that can show content. Only MenuArrow has room for content. |
| [PopoverArrow](../rhodist-pilot-bits-ui/bits-ui-popoverarrow.md) | bits-ui | Svelte | 66.3 | Both are text. Both can appear only sometimes, have text that can show content, and have an icon in text and room for content in text. | Only this one has an icon that can show content. Only PopoverArrow has room for content. |
| [TooltipArrow](../rhodist-pilot-bits-ui/bits-ui-tooltiparrow.md) | bits-ui | Svelte | 66.3 | Both are text. Both can appear only sometimes, have text that can show content, and have an icon in text and room for content in text. | Only this one has an icon that can show content. Only TooltipArrow has room for content. |
| [FormField.StateMessage](spark-ui-components-formfield-statemessage.md) | @spark-ui/components | React | 76.7 | Both are text. Both can appear only sometimes, have text that can show content, and have an icon that can show content. | Only this one has an icon in text and room for content in text. Only FormField.StateMessage has room for content and an icon. |
| [Checkbox](spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has an icon that can show content and draw a picture, and has an icon in text. |
