---
name: LayoutChrome
repository: rhodist-pilot/headlessui
source: playgrounds/react/app/layout-chrome.tsx
framework: React
written or installed: written
owner: none
score: 53.01
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input documentation
  - no known vulnerabilities
  - small dependency tree
  - ssr compatibility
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

# LayoutChrome

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LayoutChrome
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["LayoutChrome"]{1.0000, 0.8000, 0.0000, 0.0000, 0.0000, 0.9167, 0.3708, 0.8000, 0.2500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 357.9 KB of code from outside its repository, most of it from next, @edge-runtime/cookies, path-to-regexp. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 123 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `layout-chrome.tsx:93`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["KeyCaster"] --> c["LayoutChrome"]
  p1["Link"] --> c
  p2["Logo"] --> c
  c --> u0["RootLayout"]
```

**Components built on LayoutChrome**

- [RootLayout](playground-react-rootlayout.md)

## Similarity

```mermaid
quadrantChart
    title LayoutChrome
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LayoutChrome: [0.93, 0.50] radius: 8, color: #1a7f37
    RootLayout: [0.57, 0.55]
    Layout: [0.47, 0.31]
    Link: [0.47, 0.88]
    Page: [0.42, 0.36]
    HoverCardTrigger: [0.37, 0.78]
    SiteHeader: [0.32, 0.60]
    NzBreadCrumb: [0.31, 0.91]
    NzFloatButtonGroup: [0.31, 0.85]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RootLayout](playground-react-rootlayout.md) | playground-react | React | 56.3 | Both have a main that can show content, and have a link that can react to hover, be pressed and show content. | Only RootLayout can work in a form. Not found in either: what it is for. |
| [Layout](../rhodist-pilot-primitives/repo-ssr-testing-layout.md) | @repo/ssr-testing | React | 41.8 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has a main that can show content, and has room for content in a main and a link in a region. Only Layout has room for content in a link, a heading and a link. Not found in either: what it is for. |
| [Link](../vercel-next-js/next-link.md) | next | React | 75.7 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has a main that can show content, and has room for content in a main and a link in a region. Only Link has room for content in a link and a link. Not found in this one: what it is for. |
| [Page](playground-react-page.md) | playground-react | React | 44.8 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has a main that can show content, and has room for content in a main and a link in a region. Only Page has a heading that can show content, and has a heading in a list item and a link in a list item. Not found in this one: what it is for. |
| [HoverCardTrigger](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardtrigger.md) | @radix-ui/react-hover-card | React | 69.8 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has a main that can show content, and has room for content in a main and a link in a region. Only HoverCardTrigger has a link that can react to focus. Not found in this one: what it is for. |
| [SiteHeader](../rhodist-pilot-bits-ui/docs-siteheader.md) | docs | Svelte | 59.2 | Both have a link that can be pressed, show content and go somewhere, and have a link in a region. | Only this one has a main that can show content, has a link that can react to hover, and has room for content in a main. Only SiteHeader has a heading that can show content, has text that can show content, and has a heading in a region. Not found in this one: what it is for. |
| [NzBreadCrumb](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbreadcrumb.md) | ng-zorro-antd | Angular | 77.7 | Both can appear only sometimes, and have a link that can be pressed, show content and go somewhere. | Only this one has a main that can show content, has a link that can react to hover, and has room for content in a main. Only NzBreadCrumb has text that can show content, and has a link in text. Not found in either: what it is for. |
| [NzFloatButtonGroup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbuttongroup.md) | ng-zorro-antd | Angular | 73.9 | Both can react to hover, and have a link that can be pressed, show content and go somewhere. | Only this one has an icon that can draw a picture. Only NzFloatButtonGroup has a link that can open somewhere else, and has a button that can show content and be pressed. Not found in either: what it is for. |
