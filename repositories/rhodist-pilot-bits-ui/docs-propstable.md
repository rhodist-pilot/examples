---
name: PropsTable
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/api-ref/props/props-table.svelte
framework: Svelte
written or installed: written
owner: none
score: 60.92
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
rhodist version: source-42e1f44fabbe
---

# PropsTable

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PropsTable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["PropsTable"]{1.0000, 1.0000, 0.7500, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.0000, 0.3750, 0.8261}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: props. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 7 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Security

- **Raw markup.** Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 109.9 KB of code from outside its repository, most of it from tailwind-merge, phosphor-svelte, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Code"] --> c["PropsTable"]
  p1["PropsBindableBadge"] --> c
  p2["PropsRequiredBadge"] --> c
  p3["PropsTypeContent"] --> c
  p4["PropsTypeContentMobile"] --> c
  p5["Table.Body"] --> c
  p6["Table.Cell"] --> c
  p7["Table.Head"] --> c
  p8["Table.Header"] --> c
  p9["Table.Root"] --> c
  p10["1 more"] --> c
  c --> u0["ApiSection"]
```

**Components built on PropsTable**

- [ApiSection](docs-apisection.md)

## Similarity

```mermaid
quadrantChart
    title PropsTable
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PropsTable: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxItemIndicator: [0.64, 0.82]
    SegmentedControl.Indicator: [0.64, 0.79]
    SelectItemIndicator: [0.64, 0.82]
    CssVarsTable: [0.63, 0.48]
    DataAttrsTable: [0.63, 0.48]
    DataAttrsValueContent: [0.63, 0.57]
    PropsTypeContent: [0.63, 0.57]
    CssVarsDetailsMobile: [0.59, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxItemIndicator](../mui-base-ui/base-ui-react-comboboxitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for. Not found in ComboboxItemIndicator: what it is for and what it is made of. |
| [SegmentedControl.Indicator](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-indicator.md) | @spark-ui/components | React | 78.6 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for. Not found in SegmentedControl.Indicator: what it is for and what it is made of. |
| [SelectItemIndicator](../mui-base-ui/base-ui-react-selectitemindicator.md) | @base-ui/react | React | 80.2 | Both can appear only sometimes, and have text that can be hidden and show content. | Not found in this one: what it is for. Not found in SelectItemIndicator: what it is for and what it is made of. |
| [CssVarsTable](docs-cssvarstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, have text that can be hidden and show content, and have room for content in text. | Not found in either: what it is for. |
| [DataAttrsTable](docs-dataattrstable.md) | docs | Svelte | 59.8 | Both can appear only sometimes, have text that can be hidden and show content, and have room for content in text. | Not found in either: what it is for. |
| [DataAttrsValueContent](docs-dataattrsvaluecontent.md) | docs | Svelte | 65.1 | Both can appear only sometimes, have text that can be hidden and show content, and have room for content in text. | Not found in either: what it is for. |
| [PropsTypeContent](docs-propstypecontent.md) | docs | Svelte | 65.1 | Both can appear only sometimes, have text that can be hidden and show content, and have room for content in text. | Not found in either: what it is for. |
| [CssVarsDetailsMobile](docs-cssvarsdetailsmobile.md) | docs | Svelte | 64.3 | Both can appear only sometimes, and have text that can be hidden and show content. | Only this one has room for content in text. Not found in either: what it is for. |
