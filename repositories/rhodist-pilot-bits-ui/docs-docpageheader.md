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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: metadata. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 3 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 176.9 KB of code from outside its repository, mostly from tailwind-merge, runed, phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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
