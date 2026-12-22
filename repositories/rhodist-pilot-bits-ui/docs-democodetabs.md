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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, open, ref, onValueChange, items, expandable, variant, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 111.6 KB of code from outside its repository, most of it from tailwind-merge, phosphor-svelte, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
