---
name: OneTimePasswordField
repository: rhodist-pilot/primitives
source: packages/react/one-time-password-field/src/one-time-password-field.tsx
framework: React
written or installed: written
owner: none
score: 78.55
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - visual regression baseline
very similar components: none
component version: 0.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# OneTimePasswordField

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title OneTimePasswordField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["OneTimePasswordField"]{1.0000, 1.0000, 0.7891, 0.3857, 0.8000, 0.5000, 0.5583, 1.0000, 1.0000, 0.5500, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeOneTimePasswordField, children, onPaste. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 12 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 9 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 59 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 4 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 750 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `one-time-password-field.tsx:476`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **Input count.** The component takes 20 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.Root.div"] --> c["OneTimePasswordField"]
  p1["RovingFocusGroup.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title OneTimePasswordField
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    OneTimePasswordField: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonGroup: [0.37, 0.36]
    FloatButtonGroup: [0.37, 0.30]
    Select.Group: [0.37, 0.48]
    WaCarouselItem: [0.37, 0.44]
    DateRangeField: [0.37, 0.37]
    ComboboxInputGroup: [0.36, 0.59]
    BadgeGroup: [0.36, 0.50]
    ChipGroup: [0.36, 0.63]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonGroup](../rhodist-pilot-naive-ui/naive-ui-buttongroup.md) | naive-ui | Vue | 70.0 | Both are groups. Both have a group that can show content, and have room for content in a group. | Only this one can react to focus and take focus, and has a group that can react to pasting. |
| [FloatButtonGroup](../rhodist-pilot-naive-ui/naive-ui-floatbuttongroup.md) | naive-ui | Vue | 66.6 | Both are groups. Both have a group that can show content, and have room for content in a group. | Only this one can react to focus and take focus, and has a group that can react to pasting. |
| [Select.Group](../rhodist-pilot-spark-web/spark-ui-components-select-group.md) | @spark-ui/components | React | 77.4 | Both are groups. Both have a group that can show content, and have room for content in a group. | Only this one can react to focus and take focus, and has a group that can react to pasting. |
| [WaCarouselItem](../rhodist-pilot-webawesome/awesome-me-webawesome-wacarouselitem.md) | @awesome.me/webawesome | Lit | 75.1 | Both are groups. Both have a group that can show content, and have room for content in a group. | Only this one can react to focus and take focus, and has a group that can react to pasting. |
| [DateRangeField](../rhodist-pilot-bits-ui/bits-ui-daterangefield.md) | bits-ui | Svelte | 70.6 | Both are groups. Both have a group that can show content, and have room for content in a group. | Only this one can react to focus and take focus, and has a group that can react to pasting. Only DateRangeField can appear only sometimes. |
| [ComboboxInputGroup](../mui-base-ui/base-ui-react-comboboxinputgroup.md) | @base-ui/react | React | 83.8 | Both are groups. Both can be pressed, and have a group that can show content. | Only this one can react to focus and take focus, and has a group that can react to pasting. |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both are groups. Both have a group that can show content, and have room for content in a group. | Only this one can react to focus and take focus, and has a group that can react to pasting. Only BadgeGroup has a group that can carry a label. |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both are groups. Both have a group that can show content, and have room for content in a group. | Only this one can react to focus and take focus, and has a group that can react to pasting. Only ChipGroup has a group that can carry a label. |
