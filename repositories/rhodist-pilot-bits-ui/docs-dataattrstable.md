---
name: DataAttrsTable
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/api-ref/data-attrs/data-attrs-table.svelte
framework: Svelte
written or installed: written
owner: none
score: 59.84
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - import hygiene
  - input documentation
  - no raw markup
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

# DataAttrsTable

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DataAttrsTable
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DataAttrsTable"]{1.0000, 0.8000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.5000, 0.3750, 0.8261}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: dataAttrs. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 5 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Security

- **Unsafe HTML.** The component displays HTML without cleaning it first, which could let an attacker add their own. Show plain text instead, or clean the HTML with a trusted sanitizer. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 109.9 KB of code from outside its repository, mostly from tailwind-merge, phosphor-svelte, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Code"] --> c["DataAttrsTable"]
  p1["DataAttrsValueContentMobile"] --> c
  p2["DataAttrValueContent"] --> c
  p3["Table.Body"] --> c
  p4["Table.Cell"] --> c
  p5["Table.Head"] --> c
  p6["Table.Header"] --> c
  p7["Table.Root"] --> c
  p8["Table.Row"] --> c
  c --> u0["ApiSection"]
```

**Components built on DataAttrsTable**

- [ApiSection](docs-apisection.md)

## Similarity

```mermaid
quadrantChart
    title DataAttrsTable
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DataAttrsTable: [0.93, 0.50] radius: 8, color: #1a7f37
    CssVarsTable: [0.66, 0.50]
    DataAttrsValueContent: [0.66, 0.59]
    PropsTypeContent: [0.66, 0.59]
    ComboboxItemIndicator: [0.64, 0.84]
    SegmentedControl.Indicator: [0.64, 0.83]
    SelectItemIndicator: [0.64, 0.84]
    PropsTable: [0.63, 0.52]
    CssVarsDetailsMobile: [0.61, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CssVarsTable](docs-cssvarstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, have text that can be hidden and show content, and have room for content in text. | Not found in either: what it is for. |
| [DataAttrsValueContent](docs-dataattrsvaluecontent.md) | docs | Svelte | 65.1 | Both can appear only sometimes, have text that can be hidden and show content, and have room for content in text. | Not found in either: what it is for. |
| [PropsTypeContent](docs-propstypecontent.md) | docs | Svelte | 65.1 | Both can appear only sometimes, have text that can be hidden and show content, and have room for content in text. | Not found in either: what it is for. |
| [ComboboxItemIndicator](../mui-base-ui/base-ui-react-comboboxitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for. Not found in ComboboxItemIndicator: what it is for and what it is made of. |
| [SegmentedControl.Indicator](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-indicator.md) | @spark-ui/components | React | 79.4 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for. Not found in SegmentedControl.Indicator: what it is for and what it is made of. |
| [SelectItemIndicator](../mui-base-ui/base-ui-react-selectitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for. Not found in SelectItemIndicator: what it is for and what it is made of. |
| [PropsTable](docs-propstable.md) | docs | Svelte | 60.9 | Both can appear only sometimes, have text that can be hidden and show content, and have room for content in text. | Not found in either: what it is for. |
| [CssVarsDetailsMobile](docs-cssvarsdetailsmobile.md) | docs | Svelte | 64.3 | Both can appear only sometimes, and have text that can be hidden and show content. | Only this one has room for content in text. Not found in either: what it is for. |
