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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: preview, children, fileName, class, containerClass, size, name, nonExpandableItems, componentName, variant. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: preview (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 180.9 KB of code from outside its repository, mostly from tailwind-merge, runed, @stackblitz/sdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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
