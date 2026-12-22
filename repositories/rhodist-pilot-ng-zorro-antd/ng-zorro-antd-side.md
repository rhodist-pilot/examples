---
name: Side
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/side/side.component.ts
framework: Angular
written or installed: written
owner: none
score: 65.9
findings:
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - import hygiene
  - pluralization
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0-NOT-USED
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Side

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Side
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Side"]{1.0000, 1.0000, 0.1000, 0.0000, 1.0000, 0.9167, 1.0000, 0.6934, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Side"] --> u0["App"]
```

**Components built on Side**

- [App](ng-zorro-antd-app.md)

## Similarity

```mermaid
quadrantChart
    title Side
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Side: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorView: [0.43, 0.62]
    Navigation: [0.41, 0.61]
    DocsPager: [0.39, 0.43]
    A11yTextLink: [0.39, 0.31]
    TagList: [0.38, 0.43]
    Conversations: [0.35, 0.66]
    TocTree: [0.35, 0.47]
    TypographyView: [0.32, 0.70]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ColorView](../rhodist-pilot-spark-ios/sparkdemo-colorview.md) | SparkDemo | SwiftUI | 72.9 | Both are lists. Both can go somewhere and appear only sometimes, and have a list and text. | Only this one has text that can show content, and has a list in a list item and a list item in a list. Only ColorView has a list in a link, a link in a list and a region in a list. |
| [Navigation](ng-zorro-antd-navigation.md) | ng-zorro-antd | Angular | 72.6 | Both are lists. Both can go somewhere, have text that can show content, and have a list in a list item and a list item in a list. | Only Navigation can be pressed, and has a link that can open somewhere else. |
| [DocsPager](../rhodist-pilot-bits-ui/docs-docspager.md) | docs | Svelte | 61.6 | Both can go somewhere and appear only sometimes, and have text that can show content. | Only this one has a list in a list item, a list item in a list and a list. Only DocsPager has a link. Not found in DocsPager: what it is for. |
| [A11yTextLink](../rhodist-pilot-spark-web/spark-a11ytextlink.md) | spark | React | 54.6 | Both can go somewhere and appear only sometimes, and have text that can show content. | This one is a list and A11yTextLink is a region. Only this one has a list in a list item and a list item in a list. Only A11yTextLink has a link in text and room for content in a link. |
| [TagList](../rhodist-pilot-known-components/acmetag-taglist.md) | AcmeTag | SwiftUI | 61.7 | Both are lists. Both can appear only sometimes, have text that can show content, and have a list. | Only this one can go somewhere, and has a list in a list item and a list item in a list. |
| [Conversations](../ant-design-x/ant-design-x-conversations.md) | @ant-design/x | React | 75.3 | Both are lists. Both can appear only sometimes, have text that can show content, and have a list. | Only this one can go somewhere, and has a list in a list item. Only Conversations has a separator in a list and room for content in text. |
| [TocTree](../rhodist-pilot-bits-ui/docs-toctree.md) | docs | Svelte | 64.1 | Both are lists. Both can go somewhere and appear only sometimes, and have a list item in a list and a list. | Only this one has text that can show content, and has a list in a list item. Only TocTree has a link that can mark the current item. |
| [TypographyView](../rhodist-pilot-spark-ios/sparkdemo-typographyview.md) | SparkDemo | SwiftUI | 77.7 | Both are lists. Both can go somewhere and appear only sometimes, and have a list and text. | Only this one has text that can show content, and has a list in a list item and a list item in a list. Only TypographyView has a link that can hold a value, and has a link in a list. |
