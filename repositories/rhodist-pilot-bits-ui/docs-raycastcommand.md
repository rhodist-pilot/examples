---
name: RaycastCommand
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/examples/command/raycast/raycast-command.svelte
framework: Svelte
written or installed: written
owner: none
score: 62.91
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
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

# RaycastCommand

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RaycastCommand
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["RaycastCommand"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 13 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Performance

- **Dependency weight.** The component delivers 73.2 KB of code from outside its repository, most of it from runed, mode-watcher, svelte-toolbelt. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ClipboardIcon"] --> c["RaycastCommand"]
  p1["Command.Empty"] --> c
  p2["Command.Group"] --> c
  p3["Command.GroupHeading"] --> c
  p4["Command.GroupItems"] --> c
  p5["Command.Input"] --> c
  p6["Command.List"] --> c
  p7["Command.Root"] --> c
  p8["Command.Viewport"] --> c
  p9["FigmaIcon"] --> c
  p10["10 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title RaycastCommand
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RaycastCommand: [0.93, 0.50] radius: 8, color: #1a7f37
    SubCommand: [0.48, 0.54]
    MenuTrigger: [0.33, 0.71]
    Accordion.ItemTrigger: [0.33, 0.77]
    NzCollapsePanel: [0.32, 0.65]
    NgAntdColorPicker: [0.31, 0.61]
    NgAntdColorPreset: [0.31, 0.59]
    FocusSentinel: [0.26, 0.69]
    TabGroup: [0.26, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SubCommand](docs-subcommand.md) | docs | Svelte | 65.1 | Both can appear only sometimes, have a button that can open and close and be pressed, and have text that can show content. | Only this one can be hidden, and has a separator. Not found in either: what it is for. |
| [MenuTrigger](../rhodist-pilot-known-components/fixture-feature-barrel-compound-menutrigger.md) | @fixture/feature-barrel-compound | React | 75.7 | Both can show content, and have a button that can open and close and be pressed. | Only this one can be hidden, has text that can show content, and has a separator. Only MenuTrigger has a button that can show content, and has room for content in a button. Not found in this one: what it is for. |
| [Accordion.ItemTrigger](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemtrigger.md) | @spark-ui/components | React | 79.3 | Both can appear only sometimes, have a button that can open and close and be pressed, and have text that can show content. | Only this one can be hidden, and has a separator and text in a button. Only Accordion.ItemTrigger has a button that can control another part and show content, and has an icon that can show content. Not found in this one: what it is for. |
| [NzCollapsePanel](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) | ng-zorro-antd | Angular | 71.8 | Both can appear only sometimes, have a button that can open and close and be pressed, and have text that can show content. | Only this one can be hidden, and has an icon that can draw a picture. Only NzCollapsePanel has a button that can take focus and be disabled. Not found in either: what it is for. |
| [NgAntdColorPicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-ngantdcolorpicker.md) | ng-zorro-antd | Angular | 69.3 | Both can appear only sometimes, have a button that can open and close and be pressed, and have text that can show content. | Only this one can be hidden, and has an icon that can draw a picture. Only NgAntdColorPicker has a button that can take focus and be disabled. Not found in either: what it is for. |
| [NgAntdColorPreset](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-ngantdcolorpreset.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, have a button that can open and close and be pressed, and have text that can show content. | Only this one can be hidden, and has an icon that can draw a picture. Only NgAntdColorPreset has a button that can take focus and be disabled. Not found in either: what it is for. |
| [FocusSentinel](../rhodist-pilot-headlessui/headlessui-vue-focussentinel.md) | @headlessui/vue | Vue | 74.4 | Both can be hidden, appear only sometimes and show content, and have a button that can be pressed. | Only this one has a button that can open and close, has text that can show content, and has an icon that can draw a picture. Not found in this one: what it is for. Not found in FocusSentinel: what it is made of. |
| [TabGroup](../rhodist-pilot-headlessui/headlessui-vue-tabgroup.md) | @headlessui/vue | Vue | 78.8 | Both can be hidden, appear only sometimes and show content, and have a button that can be pressed. | Only this one has a button that can open and close, has text that can show content, and has an icon that can draw a picture. Not found in this one: what it is for. Not found in TabGroup: what it is made of. |
