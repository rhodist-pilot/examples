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
rhodist version: source-104857db1256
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

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: showTrigger, open. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 7 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Security

- **Unsafe HTML.** The component displays HTML without cleaning it first, which could let an attacker add their own. Show plain text instead, or clean the HTML with a trusted sanitizer. _Effort: medium._
- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 125.6 KB of code from outside its repository, mostly from tailwind-merge, flexsearch, phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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
