---
name: DialogShadowRootTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/dialog/dialog-shadow-root-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 76.46
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DialogShadowRootTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DialogShadowRootTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["DialogShadowRootTest"]{1.0000, 1.0000, 0.7500, 0.0000, 0.8308, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: portalTo. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 5 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Dialog.Close"] --> c["DialogShadowRootTest"]
  p1["Dialog.Content"] --> c
  p2["Dialog.Portal"] --> c
  p3["Dialog.Root"] --> c
  p4["Dialog.Title"] --> c
  p5["Dialog.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DialogShadowRootTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DialogShadowRootTest: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogShadowFieldTest: [0.62, 0.46]
    NavigationMenuTest: [0.46, 0.41]
    ComboboxClear: [0.35, 0.69]
    FilterDropdown: [0.31, 0.10]
    NzAlert: [0.29, 0.60]
    NzPageHeader: [0.29, 0.38]
    ComboboxChipRemove: [0.29, 0.65]
    SelectChildTriggerTest: [0.28, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DialogShadowFieldTest](tests-dialogshadowfieldtest.md) | tests | Svelte | 74.1 | Both have a button that can take focus. | Not found in either: what it is for. |
| [NavigationMenuTest](tests-navigationmenutest.md) | tests | Svelte | 71.1 | Both have a button that can take focus. | Only this one has a button. Only NavigationMenuTest can appear only sometimes, and has a button in a main and a main. Not found in this one: what it is for. |
| [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) | @base-ui/react | React | 87.9 | Both have a button that can take focus. | Only ComboboxClear can appear only sometimes, and has a button that can show content and be pressed. Not found in this one: what it is for. |
| [FilterDropdown](../rhodist-pilot-ant-design/antd-filterdropdown.md) | antd | React | 52.5 | Both have a button that can take focus. | Only FilterDropdown can appear only sometimes, has a button that can show content, and has text that can show content. Not found in either: what it is for. |
| [NzAlert](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both have a button that can take focus. | Only NzAlert can appear only sometimes, has a button that can be pressed, and has text that can show content. Not found in either: what it is for. |
| [NzPageHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both have a button that can take focus. | Only NzPageHeader can be pressed and appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 85.7 | Both have a button that can take focus. | Only ComboboxChipRemove has a button that can respond to keys, show content and be pressed. Not found in this one: what it is for. |
| [SelectChildTriggerTest](tests-selectchildtriggertest.md) | tests | Svelte | 76.0 | Both can take focus, and have a button. | Only this one has a button. Only SelectChildTriggerTest has a button in a main and a main. Not found in this one: what it is for. |
