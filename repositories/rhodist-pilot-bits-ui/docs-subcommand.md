---
name: SubCommand
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/examples/command/raycast/sub-command.svelte
framework: Svelte
written or installed: written
owner: none
score: 65.08
findings:
  - changelog
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SubCommand

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SubCommand
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["SubCommand"]{1.0000, 1.0000, 0.7000, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: listEl, inputEl, selectedValue. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 7 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Command.Group"] --> c["SubCommand"]
  p1["Command.GroupHeading"] --> c
  p2["Command.Input"] --> c
  p3["Command.List"] --> c
  p4["Command.Root"] --> c
  p5["FinderIcon"] --> c
  p6["Popover.Content"] --> c
  p7["Popover.Portal"] --> c
  p8["Popover.Root"] --> c
  p9["Popover.Trigger"] --> c
  p10["3 more"] --> c
  c --> u0["RaycastCommand"]
```

**Components built on SubCommand**

- [RaycastCommand](docs-raycastcommand.md)

## Similarity

```mermaid
quadrantChart
    title SubCommand
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SubCommand: [0.93, 0.50] radius: 8, color: #1a7f37
    RaycastCommand: [0.48, 0.46]
    Accordion.ItemTrigger: [0.41, 0.74]
    MenuTrigger: [0.39, 0.68]
    NzCollapsePanel: [0.38, 0.61]
    NgAntdColorPreset: [0.36, 0.55]
    NgAntdColorPicker: [0.35, 0.57]
    PromoBanner: [0.31, 0.38]
    TooltipTriggerDetachTest: [0.31, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RaycastCommand](docs-raycastcommand.md) | docs | Svelte | 62.9 | Both can appear only sometimes, have a button that can open and close and be pressed, and have text that can show content. | Only RaycastCommand can be hidden, and has a separator. Not found in either: what it is for. |
| [Accordion.ItemTrigger](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemtrigger.md) | @spark-ui/components | React | 79.3 | Both can appear only sometimes, have a button that can open and close and be pressed, and have text that can show content. | Only this one has text in a button. Only Accordion.ItemTrigger has a button that can control another part and show content, and has an icon that can show content. Not found in this one: what it is for. |
| [MenuTrigger](../rhodist-pilot-known-components/fixture-feature-barrel-compound-menutrigger.md) | @fixture/feature-barrel-compound | React | 75.7 | Both can show content, and have a button that can open and close and be pressed. | Only this one can appear only sometimes, has text that can show content, and has text in a button. Only MenuTrigger has a button that can show content, and has room for content in a button. Not found in this one: what it is for. |
| [NzCollapsePanel](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) | ng-zorro-antd | Angular | 71.8 | Both can appear only sometimes, have a button that can open and close and be pressed, and have text that can show content. | Only this one has an icon that can draw a picture. Only NzCollapsePanel has a button that can take focus and be disabled. Not found in either: what it is for. |
| [NgAntdColorPreset](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-ngantdcolorpreset.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, have a button that can open and close and be pressed, and have text that can show content. | Only this one has an icon that can draw a picture. Only NgAntdColorPreset has a button that can take focus and be disabled. Not found in either: what it is for. |
| [NgAntdColorPicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-ngantdcolorpicker.md) | ng-zorro-antd | Angular | 69.3 | Both can appear only sometimes, have a button that can open and close and be pressed, and have text that can show content. | Only this one has an icon that can draw a picture. Only NgAntdColorPicker has a button that can take focus and be disabled. Not found in either: what it is for. |
| [PromoBanner](../rhodist-pilot-acme-storefront/acme-storefront-promobanner.md) | @acme/storefront | Vue | 57.9 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one has a button that can open and close, has an icon that can draw a picture, and has text in a button. Not found in either: what it is for. |
| [TooltipTriggerDetachTest](tests-tooltiptriggerdetachtest.md) | tests | Svelte | 73.3 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one has a button that can open and close, has an icon that can draw a picture, and has text in a button. Not found in this one: what it is for. |
