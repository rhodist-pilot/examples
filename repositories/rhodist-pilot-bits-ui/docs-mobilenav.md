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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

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

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 262.3 KB of code from outside its repository, most of it from tailwind-variants, tailwind-merge, phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
