---
name: Search
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/search.svelte
framework: Svelte
written or installed: written
owner: none
score: 60.06
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - error containment
  - import hygiene
  - input documentation
  - no raw markup
  - pluralization
  - ssr compatibility
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
  - validated urls
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Search

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Search
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Search"]{1.0000, 0.8333, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.8000, 0.0000, 0.6957}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: showTrigger, open. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 7 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Security

- **Raw markup.** Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. _Effort: medium._
- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 125.6 KB of code from outside its repository, most of it from tailwind-merge, flexsearch, phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button.Root"] --> c["Search"]
  p1["Command.Empty"] --> c
  p2["Command.Input"] --> c
  p3["Command.LinkItem"] --> c
  p4["Command.List"] --> c
  p5["Command.Loading"] --> c
  p6["Command.Root"] --> c
  p7["Command.Viewport"] --> c
  p8["Dialog.Content"] --> c
  p9["Dialog.Description"] --> c
  p10["7 more"] --> c
  c --> u0["SiteHeader"]
```

**Components built on Search**

- [SiteHeader](docs-siteheader.md)

## Similarity

```mermaid
quadrantChart
    title Search
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Search: [0.93, 0.50] radius: 8, color: #1a7f37
    CardTimer: [0.57, 0.34]
    NzTableSorters: [0.57, 0.53]
    PriceTag: [0.57, 0.35]
    SingleNumber: [0.57, 0.76]
    SlotMachineNumber: [0.57, 0.62]
    StatisticNumber: [0.57, 0.76]
    Checkbox: [0.54, 0.85]
    Code: [0.54, 0.63]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CardTimer](docs-cardtimer.md) | docs | Svelte | 50.7 | Both can appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [NzTableSorters](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztablesorters.md) | ng-zorro-antd | Angular | 61.6 | Both can appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [PriceTag](../rhodist-pilot-acme-storefront/acme-storefront-pricetag.md) | @acme/storefront | Vue | 50.8 | Both can appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [SingleNumber](../rhodist-pilot-ant-design/antd-singlenumber.md) | antd | React | 75.9 | Both can appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [SlotMachineNumber](../rhodist-pilot-naive-ui/naive-ui-slotmachinenumber.md) | naive-ui | Vue | 67.2 | Both can appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [StatisticNumber](../rhodist-pilot-ant-design/antd-statisticnumber.md) | antd | React | 75.6 | Both can appear only sometimes, and have text that can show content. | Not found in this one: what it is for. |
| [Checkbox](../rhodist-pilot-spark-web/spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both can appear only sometimes, and have text that can show content. | Only Checkbox has room for content in text. Not found in this one: what it is for. |
| [Code](../rhodist-pilot-naive-ui/naive-ui-code.md) | naive-ui | Vue | 68.1 | Both can appear only sometimes, and have text that can show content. | Only Code has room for content in text. Not found in this one: what it is for. |
