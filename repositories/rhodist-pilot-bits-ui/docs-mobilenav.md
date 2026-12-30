---
name: MobileNav
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/navigation/mobile-nav.svelte
framework: Svelte
written or installed: written
owner: none
score: 53.5
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - import hygiene
  - pluralization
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
rhodist version: source-253f0ffe9790
---

# MobileNav

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MobileNav
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MobileNav"]{1.0000, 0.5000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.0000, 0.3750, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 262.3 KB of code from outside its repository, mostly from tailwind-variants, tailwind-merge, phosphor-svelte. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["MobileNav"]
  p1["MobileLink"] --> c
  p2["MobileMenuIcon"] --> c
  p3["Popover.Content"] --> c
  p4["Popover.Portal"] --> c
  p5["Popover.Root"] --> c
  p6["Popover.Trigger"] --> c
  p7["ScrollArea"] --> c
  c --> u0["SiteHeader"]
```

**Components built on MobileNav**

- [SiteHeader](docs-siteheader.md)

## Similarity

```mermaid
quadrantChart
    title MobileNav
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MobileNav: [0.93, 0.50] radius: 8, color: #1a7f37
    SiteHeader: [0.57, 0.59]
    MobileLink: [0.51, 0.76]
    Page: [0.48, 0.36]
    NzBreadCrumb: [0.45, 0.90]
    Layout: [0.45, 0.31]
    Link · next: [0.41, 0.87]
    Link · naive-ui: [0.40, 0.89]
    RouterLink: [0.39, 0.94]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SiteHeader](docs-siteheader.md) | docs | Svelte | 59.2 | Both have a link that can be pressed, show content and go somewhere, and have a heading that can show content. | Only this one has a heading, a link and text. Only SiteHeader has text that can show content, and has a link in a region and a heading in a region. Not found in this one: what it is for. |
| [MobileLink](docs-mobilelink.md) | docs | Svelte | 69.4 | Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, and has a heading that can show content. Not found in this one: what it is for. |
| [Page](../rhodist-pilot-headlessui/playground-react-page.md) | playground-react | React | 44.8 | Both have a link that can be pressed, show content and go somewhere, and have a heading that can show content. | Only this one has an icon that can draw a picture, and has a link. Only Page has a link that can react to hover, and has a heading in a list item and a link in a list item. Not found in this one: what it is for. |
| [NzBreadCrumb](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbreadcrumb.md) | ng-zorro-antd | Angular | 77.7 | Both can appear only sometimes, and have a link that can be pressed, show content and go somewhere. | Only this one has a heading that can show content, and has room for content in a link. Only NzBreadCrumb has text that can show content, and has a link in text. Not found in either: what it is for. |
| [Layout](../rhodist-pilot-primitives/repo-ssr-testing-layout.md) | @repo/ssr-testing | React | 41.8 | Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a heading that can show content, has an icon that can draw a picture, and has text. Only Layout has a link that can react to hover, and has room for content. Not found in either: what it is for. |
| [Link · next](../vercel-next-js/next-link.md) | next | React | 75.7 | Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a heading that can show content, and has text. Only Link · next has a link that can react to hover. Not found in this one: what it is for. |
| [Link · naive-ui](../rhodist-pilot-naive-ui/naive-ui-link.md) | naive-ui | Vue | 76.7 | Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, and has a heading that can show content. Only Link · naive-ui has a link that can carry a label, and has room for content. Not found in this one: what it is for. |
| [RouterLink](../vuejs-router/vue-router-routerlink.md) | vue-router | Vue | 79.7 | Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a heading that can show content, and has text. Only RouterLink has a link that can mark the current item, and has room for content. Not found in this one: what it is for. |
