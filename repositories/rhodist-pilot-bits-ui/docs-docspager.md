---
name: DocsPager
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/docs-pager.svelte
framework: Svelte
written or installed: written
owner: none
score: 61.62
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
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

# DocsPager

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DocsPager
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["DocsPager"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.3750, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 149.9 KB of code from outside its repository, most of it from tailwind-merge, phosphor-svelte, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Separator.Root"] --> c["DocsPager"]
  c --> u0["DocPage"]
```

**Components built on DocsPager**

- [DocPage](docs-docpage.md)

## Similarity

```mermaid
quadrantChart
    title DocsPager
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DocsPager: [0.93, 0.50] radius: 8, color: #1a7f37
    LinkSlottable · repo/ssr-testing: [0.52, 0.40]
    LinkSlottable · repo/ssr-testing: [0.52, 0.40]
    Widget: [0.49, 0.03]
    A11yTextLink: [0.45, 0.38]
    ColorView: [0.44, 0.69]
    SidebarSponsor: [0.42, 0.47]
    SidebarSponsorMobile: [0.42, 0.47]
    SidebarNavMainItems: [0.40, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [LinkSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-linkslottable.md) | @repo/ssr-testing | React | 55.5 | Both can show content, have a link that can go somewhere, and have text in a link. | Only this one can appear only sometimes, and has text that can show content. Not found in this one: what it is for. |
| [LinkSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-linkslottable.md) | @repo/ssr-testing | React | 55.5 | Both can show content, have a link that can go somewhere, and have text in a link. | Only this one can appear only sometimes, and has text that can show content. Not found in this one: what it is for. |
| [Widget](../rhodist-pilot-known-components/fixture-scoring-button-bad-widget.md) | @fixture/scoring-button-bad | React | 33.4 | Both have a link that can go somewhere, and have text that can show content. | Only this one can appear only sometimes. Only Widget can be pressed. Not found in either: what it is for. |
| [A11yTextLink](../rhodist-pilot-spark-web/spark-a11ytextlink.md) | spark | React | 54.6 | Both can appear only sometimes, have a link that can go somewhere, have text that can show content, and have text in a link. | Only this one has a link. Only A11yTextLink has a link that can show content, and has a link in text and text in a region. Not found in this one: what it is for. |
| [ColorView](../rhodist-pilot-spark-ios/sparkdemo-colorview.md) | SparkDemo | SwiftUI | 72.9 | Both can appear only sometimes, have a link that can go somewhere, and have text. | Only this one has text that can show content, and has text in a link and a link. Only ColorView has a list in a link, a link in a list and a region in a list. Not found in this one: what it is for. |
| [SidebarSponsor](docs-sidebarsponsor.md) | docs | Svelte | 59.9 | Both have a link that can go somewhere, and have text in a link. | Only this one can appear only sometimes, and has text that can show content. Only SidebarSponsor has an icon that can draw a picture, and has a heading in a link and an icon in a link. Not found in this one: what it is for. |
| [SidebarSponsorMobile](docs-sidebarsponsormobile.md) | docs | Svelte | 59.9 | Both have a link that can go somewhere, and have text in a link. | Only this one can appear only sometimes, and has text that can show content. Only SidebarSponsorMobile has an icon that can draw a picture, and has a heading in a link and an icon in a link. Not found in this one: what it is for. |
| [SidebarNavMainItems](docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both have a link that can go somewhere, have text that can show content, and have text in a link. | Only SidebarNavMainItems has a link that can open somewhere else and show content. Not found in this one: what it is for. |
