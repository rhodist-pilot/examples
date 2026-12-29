---
name: FormField.CharactersCount
repository: rhodist-pilot/spark-web
source: packages/components/src/form-field/FormFieldCharactersCount.tsx
framework: React
written or installed: written
owner: none
score: 80.7
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - translatable text
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# FormField.CharactersCount

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FormField.CharactersCount
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FormField.CharactersCount"]{1.0000, 1.0000, 0.8667, 0.7292, 0.7000, 0.1667, 1.0000, 0.8819, 0.6667, 0.2000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FormFieldMessage"] --> c["FormField.CharactersCount"]
```

## Similarity

```mermaid
quadrantChart
    title FormField.CharactersCount
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FormField.CharactersCount: [0.93, 0.50] radius: 8, color: #1a7f37
    WaNumberTicker: [0.50, 0.42]
    WaCounter: [0.49, 0.46]
    DatePickerHeadline: [0.45, 0.66]
    CartBadge: [0.42, 0.24]
    FocusGuard: [0.41, 0.42]
    PriceTag: [0.39, 0.03]
    SingleNumber: [0.39, 0.42]
    SlotMachineNumber: [0.39, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaNumberTicker](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberticker.md) | @awesome.me/webawesome | Lit | 75.8 | Both are text. Both can appear only sometimes, and have text that can be hidden and show content. | Only this one has text that can announce changes. |
| [WaCounter](../rhodist-pilot-webawesome/awesome-me-webawesome-wacounter.md) | @awesome.me/webawesome | Lit | 78.2 | Both are text. Both can appear only sometimes, and have text that can be hidden and show content. | Only this one has text that can announce changes. Only WaCounter has room for content. |
| [DatePickerHeadline](../compose-material3/material3-datepickerheadline.md) | material3 | Jetpack Compose | 90.4 | Both are text. Both have text that can announce changes and show content. | Only this one can appear only sometimes, and has text that can be hidden. Only DatePickerHeadline has text that can set how many lines it shows and carry a label. |
| [CartBadge](../rhodist-pilot-acme-storefront/acme-storefront-cartbadge.md) | @acme/storefront | Vue | 65.1 | Both are text. Both can appear only sometimes, and have text that can be hidden and show content. | Only this one has text that can announce changes. Only CartBadge has text that can carry a label, and has room for content in text. |
| [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) | @base-ui/react | React | 76.0 | Both are text. Both have text that can be hidden and show content. | Only this one can appear only sometimes, and has text that can announce changes. Only FocusGuard has text that can take focus. |
| [PriceTag](../rhodist-pilot-acme-storefront/acme-storefront-pricetag.md) | @acme/storefront | Vue | 50.8 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can announce changes and be hidden. |
| [SingleNumber](../rhodist-pilot-ant-design/antd-singlenumber.md) | antd | React | 75.9 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can announce changes and be hidden. |
| [SlotMachineNumber](../rhodist-pilot-naive-ui/naive-ui-slotmachinenumber.md) | naive-ui | Vue | 67.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can announce changes and be hidden. |
