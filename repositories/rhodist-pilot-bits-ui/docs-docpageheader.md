---
name: DocPageHeader
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/doc-page-header.svelte
framework: Svelte
written or installed: written
owner: none
score: 61.56
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - error containment
  - import hygiene
  - input documentation
  - loading state handling
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# DocPageHeader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DocPageHeader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["DocPageHeader"]{1.0000, 1.0000, 0.7500, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: metadata. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 3 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 176.9 KB of code from outside its repository, most of it from tailwind-merge, runed, phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Check"] --> c["DocPageHeader"]
  p1["Copy"] --> c
  p2["CopyPageDropdown"] --> c
  p3["PageHeader"] --> c
  p4["PageHeaderDescription"] --> c
  p5["PageHeaderHeading"] --> c
  p6["SidebarSponsorMobile"] --> c
  c --> u0["DocPage"]
```

**Components built on DocPageHeader**

- [DocPage](docs-docpage.md)

## Similarity

```mermaid
quadrantChart
    title DocPageHeader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DocPageHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    DocPage: [0.55, 0.51]
    NzCodeBox: [0.43, 0.49]
    Header: [0.42, 0.45]
    Footer: [0.42, 0.59]
    SiteHeader: [0.39, 0.46]
    A11yToast: [0.37, 0.43]
    A11yMenu: [0.35, 0.47]
    NzFloatButtonGroup: [0.35, 0.71]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DocPage](docs-docpage.md) | docs | Svelte | 62.0 | Both have a button that can react to hover and react to focus, have a link that can open somewhere else, and have a region that can show content. | This one is a region and DocPage is a main. Only DocPage has a link that can mark the current item and show content, and has a link in a complementary. |
| [NzCodeBox](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcodebox.md) | ng-zorro-antd | Angular | 60.7 | Both are regions. Both can be pressed, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a button that can react to hover and react to focus, and has text that can be hidden. Only NzCodeBox can show an image or media and carry a label, and has text that can be pressed. |
| [Header](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-header.md) | ng-zorro-antd | Angular | 58.5 | Both are regions. Both have a link that can open somewhere else and go somewhere, have text that can be hidden, and have a button that can be pressed. | Only this one has a button that can react to hover and react to focus, and has a region that can show content. Only Header has a link that can be hidden, take focus and show content. |
| [Footer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-footer.md) | ng-zorro-antd | Angular | 66.8 | Both are regions. Both have a link that can open somewhere else and go somewhere, have text that can show content, and have text in a region. | Only this one has a button that can react to hover and react to focus, and has a region that can show content. Only Footer can carry a label, and has a link that can show content. |
| [SiteHeader](docs-siteheader.md) | docs | Svelte | 59.2 | Both are regions. Both can be pressed, have a heading that can show content, have a link that can go somewhere, and have text that can show content. | Only this one has a button that can react to hover, has a link that can open somewhere else, and has a region that can show content. Only SiteHeader has a link that can be pressed and show content, and has an icon in a region. |
| [A11yToast](../rhodist-pilot-spark-web/spark-a11ytoast.md) | spark | React | 57.5 | Both are regions. Both have a region that can show content, have a button that can react to focus, have a heading that can show content, and have text that can be hidden. | Only this one has a link that can open somewhere else and go somewhere, and has a heading in a link. Only A11yToast has a region that can react to focus, react to hover and be pressed. |
| [A11yMenu](../rhodist-pilot-spark-web/spark-a11ymenu.md) | spark | React | 59.7 | Both are regions. Both can react to focus, have a link that can open somewhere else and go somewhere, and have text that can be hidden. | Only this one has a button that can react to hover, and has a heading in a link. Only A11yMenu has a menu checkbox that can be on or off and be pressed, and has a menu radio button that can be on or off. |
| [NzFloatButtonGroup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbuttongroup.md) | ng-zorro-antd | Angular | 73.9 | Both can react to hover, have a link that can open somewhere else and go somewhere, and have a button that can be pressed. | Only this one has a button that can react to focus, has text that can be hidden, and has a heading in a region. Only NzFloatButtonGroup has a link that can be pressed and show content, and has a button that can show content. Not found in NzFloatButtonGroup: what it is for. |
