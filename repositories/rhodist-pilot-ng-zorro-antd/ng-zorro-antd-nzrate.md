---
name: NzRate
repository: rhodist-pilot/ng-zorro-antd
source: components/rate/rate.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 69.11
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - loading state handling
  - pluralization
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzRate

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzRate
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzRate"]{1.0000, 0.9857, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 0.0000, 0.4000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzAllowClear, nzAllowHalf, nzDisabled, nzAutoFocus, nzCharacter, nzCount, nzTooltips, onNzOnBlur, onNzOnFocus, onNzOnHoverChange, onNzOnKeyDown. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 91149 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 14669 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 8.3 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title NzRate
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzRate: [0.93, 0.50] radius: 8, color: #1a7f37
    Rate: [0.55, 0.57]
    ScrollingList.Items: [0.34, 0.67]
    NzPaginationDefault: [0.30, 0.47]
    Paragraph: [0.30, 0.54]
    NzTabNavOperation: [0.29, 0.59]
    NzTimeline: [0.28, 0.49]
    NzListItemActions: [0.26, 0.49]
    NzPaginationSimple: [0.25, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Rate](../react-component-rate/rc-component-rate-rate.md) | @rc-component/rate | React | 73.3 | Both are lists. Both have a list that can react to hover, react to focus, take focus and respond to keys. | Only Rate has a radio button that can react to hover, respond to keys and take focus. |
| [ScrollingList.Items](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-items.md) | @spark-ui/components | React | 79.3 | Both are lists. Both have a list that can respond to keys. | Only this one has a list that can react to hover, react to focus and take focus. Only ScrollingList.Items has a list that can show content, and has room for content in a list. |
| [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) | ng-zorro-antd | Angular | 67.0 | Both are lists. Both have a list item in a list and a list. | Only this one has a list that can react to hover, react to focus and take focus. Only NzPaginationDefault can appear only sometimes, and has a list item that can be disabled and show content. |
| [Paragraph](../rhodist-pilot-ant-design/antd-paragraph.md) | antd | React | 71.7 | Both are lists. Both have a list item in a list and a list. | Only this one has a list that can react to hover, react to focus and take focus. Only Paragraph can appear only sometimes. |
| [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both are lists. Both can react to hover and take focus, and have a list item in a list and a list. | Only this one has a list that can react to focus, take focus and respond to keys. Only NzTabNavOperation has a button that can be hidden and react to hover, and has a list item that can be pressed. |
| [NzTimeline](ng-zorro-antd-nztimeline.md) | ng-zorro-antd | Angular | 68.6 | Both are lists. Both have a list item in a list and a list. | Only this one has a list that can react to hover, react to focus and take focus. Only NzTimeline can appear only sometimes, has a list that can show content, and has room for content. |
| [NzListItemActions](ng-zorro-antd-nzlistitemactions.md) | ng-zorro-antd | Angular | 68.8 | Both are lists. Both have a list item in a list and a list. | Only this one has a list that can react to hover, react to focus and take focus. Only NzListItemActions can appear only sometimes, has a list item that can show content, and has text in a list item. |
| [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) | ng-zorro-antd | Angular | 71.6 | Both are lists. Both can respond to keys, and have a list item in a list and a list. | Only this one has a list that can react to hover, react to focus and take focus. Only NzPaginationSimple has a list item that can be disabled, carry a label and be pressed. |
