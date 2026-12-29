---
name: DocPage
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/doc-page.svelte
framework: Svelte
written or installed: written
owner: none
score: 62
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
  - pluralization
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DocPage

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DocPage
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DocPage"]{1.0000, 0.8000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: component, metadata, schemas. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 222.3 KB of code from outside its repository, mostly from tailwind-merge, phosphor-svelte, runed. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DocPageHeader"] --> c["DocPage"]
  p1["DocsPager"] --> c
  p2["Metadata"] --> c
  p3["PageComponent"] --> c
  p4["SidebarSponsor"] --> c
  p5["Toc"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DocPage
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DocPage: [0.93, 0.50] radius: 8, color: #1a7f37
    DocPageHeader: [0.55, 0.49]
    NzFloatButtonGroup: [0.32, 0.70]
    SidebarNav: [0.27, 0.48]
    App: [0.27, 0.41]
    WaBreadcrumbItem: [0.26, 0.78]
    NzFloatButton: [0.26, 0.62]
    NzFloatButtonTop: [0.26, 0.49]
    Header: [0.24, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DocPageHeader](docs-docpageheader.md) | docs | Svelte | 61.6 | Both have a button that can react to hover and react to focus, have a link that can open somewhere else, and have a region that can show content. | This one is a main and DocPageHeader is a region. Only this one has a link that can mark the current item and show content, and has a link in a complementary. |
| [NzFloatButtonGroup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbuttongroup.md) | ng-zorro-antd | Angular | 73.9 | Both can react to hover, and have a link that can open somewhere else, show content and go somewhere. | Only this one has a link that can mark the current item, has a button that can react to focus, and has text that can be hidden. Only NzFloatButtonGroup can carry a label, has a link that can be pressed, and has a button that can show content. Not found in NzFloatButtonGroup: what it is for. |
| [SidebarNav](docs-sidebarnav.md) | docs | Svelte | 60.7 | Both have a link that can open somewhere else, show content and go somewhere, and have a heading that can show content. | This one is a main and SidebarNav is a complementary. Only this one has a link that can mark the current item, has a button that can react to hover, and has a region that can show content. Only SidebarNav has a heading in a navigation, a link in a navigation and a navigation in a complementary. |
| [App](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-app.md) | ng-zorro-antd | Angular | 56.4 | Both have a link that can open somewhere else, show content and go somewhere, and have a region that can show content. | Only this one has a link that can mark the current item, and has a button that can react to hover and react to focus. Only App has a link that can be hidden and take focus, and has a list item that can be pressed. Not found in App: what it is for. |
| [WaBreadcrumbItem](../rhodist-pilot-webawesome/awesome-me-webawesome-wabreadcrumbitem.md) | @awesome.me/webawesome | Lit | 78.8 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can be hidden. | This one is a main and WaBreadcrumbItem is a link. Only this one has a link that can mark the current item, has a button that can react to hover, and has a region that can show content. Only WaBreadcrumbItem has a button that can show content, and has room for content in a link and room for content in a button. |
| [NzFloatButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbutton.md) | ng-zorro-antd | Angular | 68.9 | Both have a link that can open somewhere else, show content and go somewhere, and have a button that can be pressed. | Only this one has a link that can mark the current item, and has a button that can react to hover and react to focus. Only NzFloatButton can carry a label, has a link that can be pressed, and has a button that can show content. Not found in NzFloatButton: what it is for. |
| [NzFloatButtonTop](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbuttontop.md) | ng-zorro-antd | Angular | 61.3 | Both have a link that can open somewhere else, show content and go somewhere, and have a button that can be pressed. | Only this one has a link that can mark the current item, and has a button that can react to hover and react to focus. Only NzFloatButtonTop can carry a label, has a link that can be pressed, and has a button that can show content. Not found in NzFloatButtonTop: what it is for. |
| [Header](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-header.md) | ng-zorro-antd | Angular | 58.5 | Both have a link that can open somewhere else, show content and go somewhere, and have text that can be hidden. | This one is a main and Header is a region. Only this one has a link that can mark the current item, has a button that can react to hover, and has a region that can show content. Only Header has a link that can be hidden and take focus, and has an image that can show an image or media. |
