---
name: Layout
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/layout.tsx
framework: React
written or installed: written
owner: none
score: 41.83
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - few hardcoded values
  - few runtime dependencies
  - import hygiene
  - input documentation
  - no known vulnerabilities
  - spacing tokens
  - state coverage
  - style overrides
  - test existence
  - theme compatibility
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Layout

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Layout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Layout"]{0.2400, 0.8000, 0.0000, 0.0000, 0.8571, 0.9167, 0.5000, 0.0526, 0.6250, 1.0000}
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

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 36 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 4 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. Update or replace them, critical ones first. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 155.1 KB of code from outside its repository, mostly from next, path-to-regexp, @swc/helpers. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Link"] --> c["Layout"]
  p1["React.StrictMode"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Layout
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Layout: [0.93, 0.50] radius: 8, color: #1a7f37
    Link · next: [0.67, 0.97]
    Page: [0.56, 0.55]
    HoverCardTrigger: [0.49, 0.97]
    LayoutChrome: [0.47, 0.69]
    MobileLink: [0.46, 0.96]
    MobileNav: [0.45, 0.69]
    RootLayout: [0.40, 0.74]
    Link · naive-ui: [0.39, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Link · next](../vercel-next-js/next-link.md) | next | React | 75.7 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has a heading and room for content. Not found in this one: what it is for. |
| [Page](../rhodist-pilot-headlessui/playground-react-page.md) | playground-react | React | 44.8 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has a link and room for content. Only Page has a heading that can show content, and has a heading in a list item and a link in a list item. Not found in this one: what it is for. |
| [HoverCardTrigger](radix-ui-react-hover-card-hovercardtrigger.md) | @radix-ui/react-hover-card | React | 69.8 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has room for content in a link, a heading and room for content. Only HoverCardTrigger has a link that can react to focus. Not found in this one: what it is for. |
| [LayoutChrome](../rhodist-pilot-headlessui/playground-react-layoutchrome.md) | playground-react | React | 53.0 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has room for content in a link, a heading and a link. Only LayoutChrome has a main that can show content, and has room for content in a main and a link in a region. Not found in either: what it is for. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, has a link that can react to hover, and has a heading. Not found in this one: what it is for. |
| [MobileNav](../rhodist-pilot-bits-ui/docs-mobilenav.md) | docs | Svelte | 53.5 | Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a link that can react to hover, and has room for content. Only MobileNav has a heading that can show content, has an icon that can draw a picture, and has text. Not found in either: what it is for. |
| [RootLayout](../rhodist-pilot-headlessui/playground-react-rootlayout.md) | playground-react | React | 56.3 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has room for content in a link. Only RootLayout can work in a form, has a main that can show content, and has room for content in a main. Not found in either: what it is for. |
| [Link · naive-ui](../rhodist-pilot-naive-ui/naive-ui-link.md) | naive-ui | Vue | 76.7 | Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, has a link that can react to hover, and has a heading. Only Link · naive-ui has a link that can carry a label. Not found in this one: what it is for. |
