---
name: RootLayout
repository: rhodist-pilot/headlessui
source: playgrounds/react/app/layout.tsx
framework: React
written or installed: written
owner: none
score: 56.29
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - no known vulnerabilities
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RootLayout

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RootLayout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["RootLayout"]{1.0000, 0.8000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 1.0000, 0.6250, 1.0000}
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

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `layout.tsx:7`: Missing lang attribute.

### Impact

```mermaid
flowchart LR
  p0["LayoutChrome"] --> c["RootLayout"]
  p1["Suspense"] --> c
```

## Similarity

```mermaid
quadrantChart
    title RootLayout
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RootLayout: [0.93, 0.50] radius: 8, color: #1a7f37
    LayoutChrome: [0.57, 0.45]
    Layout: [0.40, 0.26]
    Link: [0.40, 0.82]
    Page: [0.36, 0.31]
    HoverCardTrigger: [0.33, 0.73]
    WaPage: [0.30, 0.62]
    SiteHeader: [0.28, 0.55]
    NzFloatButtonGroup: [0.27, 0.79]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [LayoutChrome](playground-react-layoutchrome.md) | playground-react | React | 53.0 | Both have a main that can show content, and have a link that can react to hover, be pressed and show content. | Only this one can work in a form. Not found in either: what it is for. |
| [Layout](../rhodist-pilot-primitives/repo-ssr-testing-layout.md) | @repo/ssr-testing | React | 41.8 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one can work in a form, has a main that can show content, and has room for content in a main. Only Layout has room for content in a link. Not found in either: what it is for. |
| [Link](../vercel-next-js/next-link.md) | next | React | 75.7 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one can work in a form, has a main that can show content, and has room for content in a main. Only Link has room for content in a link. Not found in this one: what it is for. |
| [Page](playground-react-page.md) | playground-react | React | 44.8 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one can work in a form, has a main that can show content, and has room for content in a main. Only Page has a heading that can show content, and has a heading in a list item and a link in a list item. Not found in this one: what it is for. |
| [HoverCardTrigger](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardtrigger.md) | @radix-ui/react-hover-card | React | 69.8 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one can work in a form, has a main that can show content, and has room for content in a main. Only HoverCardTrigger has a link that can react to focus. Not found in this one: what it is for. |
| [WaPage](../rhodist-pilot-webawesome/awesome-me-webawesome-wapage.md) | @awesome.me/webawesome | Lit | 63.7 | Both can work in a form, and have a link that can be pressed, show content and go somewhere. | Only this one has a link that can react to hover, and has a link in a region and an icon in a link. Only WaPage has a navigation that can show content, and has room for content in a link. Not found in this one: what it is for. |
| [SiteHeader](../rhodist-pilot-bits-ui/docs-siteheader.md) | docs | Svelte | 59.2 | Both have a link that can be pressed, show content and go somewhere, and have a link in a region. | Only this one can work in a form, has a main that can show content, and has a link that can react to hover. Only SiteHeader has a heading that can show content, has text that can show content, and has a heading in a region. Not found in this one: what it is for. |
| [NzFloatButtonGroup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbuttongroup.md) | ng-zorro-antd | Angular | 73.9 | Both can react to hover, and have a link that can be pressed, show content and go somewhere. | Only this one can work in a form, and has an icon that can draw a picture. Only NzFloatButtonGroup has a link that can open somewhere else, and has a button that can show content and be pressed. Not found in either: what it is for. |
