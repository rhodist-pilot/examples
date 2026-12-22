---
name: NzAnchorLink
repository: rhodist-pilot/ng-zorro-antd
source: components/anchor/anchor-link.component.ts
framework: Angular
written or installed: written
owner: "@cipchk"
score: 75.25
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components:
  - Anchor.Link
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzAnchorLink

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzAnchorLink
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzAnchorLink"]{1.0000, 1.0000, 0.7333, 0.0000, 0.5385, 0.5952, 0.9167, 1.0000, 1.0000, 0.3333, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzHref, nzTarget, nzTitle. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 65563 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.6 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10990 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzHref. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzAnchorLink
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzAnchorLink: [0.93, 0.50] radius: 8, color: #1a7f37
    Anchor.Link: [0.80, 0.52]
    SidebarNavMainItems: [0.66, 0.31]
    Link: [0.62, 0.52]
    Menu.LinkItem: [0.55, 0.65]
    Card: [0.54, 0.36]
    A: [0.54, 0.31]
    NzFloatButton: [0.54, 0.39]
    NzFloatButtonTop: [0.54, 0.27]
```

The most similar is Anchor.Link. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Anchor.Link](../rhodist-pilot-ant-design/antd-anchor-link.md) | antd | React | 76.5 | Both are links. Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has text that can show content, and has text in a link. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both are links. Both have a link that can open somewhere else, show content and go somewhere, and have text that can show content. | Only this one has a link that can carry a label and be pressed, and has room for content. |
| [Link](../rhodist-pilot-naive-ui/naive-ui-link.md) | naive-ui | Vue | 76.7 | Both are links. Both have a link that can carry a label, be pressed, show content and go somewhere. | Only this one has a link that can open somewhere else, has text that can show content, and has text in a link. Only Link has room for content in a link. |
| [Menu.LinkItem](../rhodist-pilot-spark-web/spark-ui-components-menu-linkitem.md) | @spark-ui/components | React | 84.1 | Both are links. Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a link that can carry a label, be pressed and show content. Only Menu.LinkItem has an icon that can show content, and has an icon in a link and room for content in text. |
| [Card](../rhodist-pilot-spark-web/spark-documentation-helpers-card-index-card.md) | spark | React | 66.9 | Both are links. Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a link. | Only this one has a link that can carry a label, be pressed and show content. Only Card has a separator in a link and room for content in a link. |
| [A](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | Both are links. Both have a link that can open somewhere else, show content and go somewhere. | Only this one has a link that can carry a label and be pressed, and has text that can show content. Only A has room for content in a link. |
| [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) | ng-zorro-antd | Angular | 68.9 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one has room for content. Only NzFloatButton has a button that can show content and be pressed, and has text in a button. Not found in NzFloatButton: what it is for. |
| [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) | ng-zorro-antd | Angular | 61.3 | Both have a link that can open somewhere else, be pressed, show content and go somewhere. | Only this one has room for content. Only NzFloatButtonTop has a button that can show content and be pressed, and has text in a button. Not found in NzFloatButtonTop: what it is for. |
