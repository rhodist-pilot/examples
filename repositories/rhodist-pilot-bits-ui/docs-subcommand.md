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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: listEl, inputEl, selectedValue. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 7 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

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
