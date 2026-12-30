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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 357.9 KB of code from outside its repository, mostly from next, @edge-runtime/cookies, path-to-regexp. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `layout-chrome.tsx:93`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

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
