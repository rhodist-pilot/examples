---
name: Page
repository: rhodist-pilot/headlessui
source: playgrounds/react/app/page.tsx
framework: React
written or installed: written
owner: none
score: 44.83
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - loading state handling
  - no known vulnerabilities
  - pluralization
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Page

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Page
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Page"]{1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.9167, 0.3708, 0.4000, 0.0000, 0.3750, 1.0000}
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

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 154.6 KB of code from outside its repository, mostly from next, path-to-regexp, @swc/helpers. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Examples"] --> c["Page"]
  p1["Link"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Page: [0.93, 0.50] radius: 8, color: #1a7f37
    Layout: [0.56, 0.45]
    Link: [0.54, 0.97]
    MobileNav: [0.48, 0.64]
    LayoutChrome: [0.42, 0.64]
    SiteHeader: [0.42, 0.74]
    HoverCardTrigger: [0.41, 0.92]
    RootLayout: [0.36, 0.69]
    MobileLink: [0.35, 0.91]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Layout](../rhodist-pilot-primitives/repo-ssr-testing-layout.md) | @repo/ssr-testing | React | 41.8 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has a heading that can show content, and has a heading in a list item and a link in a list item. Only Layout has a link and room for content. Not found in Layout: what it is for. |
| [Link](../vercel-next-js/next-link.md) | next | React | 75.7 | Both have a link that can react to hover, be pressed, show content and go somewhere. | This one is text and Link is a link. Only this one has a heading that can show content, and has a heading in a list item and a link in a list item. |
| [MobileNav](../rhodist-pilot-bits-ui/docs-mobilenav.md) | docs | Svelte | 53.5 | Both have a link that can be pressed, show content and go somewhere, and have a heading that can show content. | Only this one has a link that can react to hover, and has a heading in a list item and a link in a list item. Only MobileNav has an icon that can draw a picture, and has a link. Not found in MobileNav: what it is for. |
| [LayoutChrome](playground-react-layoutchrome.md) | playground-react | React | 53.0 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has a heading that can show content, and has a heading in a list item and a link in a list item. Only LayoutChrome has a main that can show content, and has room for content in a main and a link in a region. Not found in LayoutChrome: what it is for. |
| [SiteHeader](../rhodist-pilot-bits-ui/docs-siteheader.md) | docs | Svelte | 59.2 | Both have a link that can be pressed, show content and go somewhere, and have a heading that can show content. | This one is text and SiteHeader is a region. Only this one has a link that can react to hover, and has a heading in a list item and a link in a list item. Only SiteHeader has text that can show content, and has a link in a region and a heading in a region. |
| [HoverCardTrigger](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardtrigger.md) | @radix-ui/react-hover-card | React | 69.8 | Both have a link that can react to hover, be pressed, show content and go somewhere. | This one is text and HoverCardTrigger is a link. Only this one has a heading that can show content, and has a heading in a list item and a link in a list item. Only HoverCardTrigger has a link that can react to focus. |
| [RootLayout](playground-react-rootlayout.md) | playground-react | React | 56.3 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has a heading that can show content, and has a heading in a list item and a link in a list item. Only RootLayout can work in a form, has a main that can show content, and has room for content in a main. Not found in RootLayout: what it is for. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | This one is text and MobileLink is a link. Only this one has a link that can react to hover, has a heading that can show content, and has a heading in a list item. |
