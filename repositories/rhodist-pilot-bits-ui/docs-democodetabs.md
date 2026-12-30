---
name: DemoCodeTabs
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/demo-code-tabs.svelte
framework: Svelte
written or installed: written
owner: none
score: 66.52
findings:
  - changelog
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - error containment
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DemoCodeTabs

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DemoCodeTabs
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["DemoCodeTabs"]{1.0000, 1.0000, 0.9063, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.4000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, open, ref, onValueChange, items, expandable, variant, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 111.6 KB of code from outside its repository, mostly from tailwind-merge, phosphor-svelte, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Check"] --> c["DemoCodeTabs"]
  p1["Collapsible.Trigger"] --> c
  p2["CopySimple"] --> c
  p3["Tabs.List"] --> c
  p4["Tabs.Root"] --> c
  p5["Tabs.Trigger"] --> c
  c --> u0["DemoCodeContainer"]
```

**Components built on DemoCodeTabs**

- [DemoCodeContainer](docs-democodecontainer.md)

## Similarity

```mermaid
quadrantChart
    title DemoCodeTabs
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DemoCodeTabs: [0.93, 0.50] radius: 8, color: #1a7f37
    DemoCodeContainer: [0.70, 0.43]
    Chip: [0.61, 0.86]
    Tag: [0.61, 0.67]
    Banner: [0.58, 0.66]
    CopyCodeButton: [0.52, 0.51]
    ComponentPreview: [0.52, 0.38]
    CopyBtn: [0.52, 0.53]
    SandpackPreview: [0.51, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DemoCodeContainer](docs-democodecontainer.md) | docs | Svelte | 62.0 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Not found in either: what it is for. |
| [Chip](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chip.md) | @fixture/feature-vue-indirection | Vue | 88.2 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a button and room for content. Only Chip has a button in text and room for content in text. Not found in this one: what it is for. |
| [Tag](../rhodist-pilot-known-components/fixture-feature-unshipped-demo-tag.md) | @fixture/feature-unshipped-demo | React | 76.5 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a button and room for content. Only Tag has a button in text and room for content in text. Not found in this one: what it is for. |
| [Banner](../vendor-ui-kit/vendor-ui-kit-banner.md) | @vendor/ui-kit | React | 76.1 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a button, text and room for content. Only Banner has a button in a status, a status and text in a status. Not found in this one: what it is for. |
| [CopyCodeButton](docs-copycodebutton.md) | docs | Svelte | 67.1 | Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only this one has text that can show content, and has room for content. Not found in this one: what it is for. |
| [ComponentPreview](docs-componentpreview.md) | docs | Svelte | 59.5 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only ComponentPreview has an icon that can be hidden and draw a picture. Not found in either: what it is for. |
| [CopyBtn](../rhodist-pilot-ant-design/antd-copybtn.md) | antd | React | 68.1 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only CopyBtn has a button that can take focus, and has room for content in text. Not found in this one: what it is for. |
| [SandpackPreview](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md) | @codesandbox/sandpack-react | React | 68.1 | Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only this one has text that can show content. Not found in either: what it is for. |
