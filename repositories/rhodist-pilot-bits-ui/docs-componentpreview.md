---
name: ComponentPreview
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/component-preview.svelte
framework: Svelte
written or installed: written
owner: none
score: 59.47
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ComponentPreview

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComponentPreview
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ComponentPreview"]{1.0000, 0.6548, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.2143, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: preview, children, fileName, class, containerClass, size, name, nonExpandableItems, componentName, variant. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: preview (slot). _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 180.9 KB of code from outside its repository, most of it from tailwind-merge, runed, @stackblitz/sdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DemoCodeContainer"] --> c["ComponentPreview"]
  p1["DemoContainer"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ComponentPreview
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComponentPreview: [0.93, 0.50] radius: 8, color: #1a7f37
    DemoCodeContainer: [0.52, 0.54]
    DemoCodeTabs: [0.52, 0.62]
    SparkTextLink: [0.44, 0.89]
    Chip: [0.43, 0.97]
    Tag: [0.43, 0.78]
    CopyBtn: [0.41, 0.64]
    Banner: [0.40, 0.78]
    SandpackPreview: [0.38, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DemoCodeContainer](docs-democodecontainer.md) | docs | Svelte | 62.0 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has an icon that can be hidden and draw a picture. Not found in either: what it is for. |
| [DemoCodeTabs](docs-democodetabs.md) | docs | Svelte | 66.5 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has an icon that can be hidden and draw a picture. Not found in either: what it is for. |
| [SparkTextLink](../rhodist-pilot-spark-ios/sparkcomponenttextlink-sparktextlink.md) | SparkComponentTextLink | SwiftUI | 83.1 | Both can be hidden and appear only sometimes, and have a button that can carry a label and be pressed. | Only this one has an icon that can be hidden, and has text that can show content. Only SparkTextLink has text in a button. Not found in this one: what it is for. |
| [Chip](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chip.md) | @fixture/feature-vue-indirection | Vue | 88.2 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has an icon that can be hidden, and has a button and room for content. Only Chip has a button in text and room for content in text. Not found in this one: what it is for. |
| [Tag](../rhodist-pilot-known-components/fixture-feature-unshipped-demo-tag.md) | @fixture/feature-unshipped-demo | React | 76.5 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has an icon that can be hidden, and has a button and room for content. Only Tag has a button in text and room for content in text. Not found in this one: what it is for. |
| [CopyBtn](../rhodist-pilot-ant-design/antd-copybtn.md) | antd | React | 68.1 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has an icon that can be hidden and draw a picture. Only CopyBtn has a button that can take focus, and has room for content in text. Not found in this one: what it is for. |
| [Banner](../vendor-ui-kit/vendor-ui-kit-banner.md) | @vendor/ui-kit | React | 76.1 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has an icon that can be hidden, and has a button and text. Only Banner has a button in a status, a status and text in a status. Not found in this one: what it is for. |
| [SandpackPreview](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md) | @codesandbox/sandpack-react | React | 68.1 | Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only this one has an icon that can be hidden and draw a picture, and has text that can show content. Not found in either: what it is for. |
