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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeOneTimePasswordField, children, onPaste. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 12 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 59. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 4 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 750 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `one-time-password-field.tsx:476`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### API Design

- **Input count.** The component takes 20 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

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
