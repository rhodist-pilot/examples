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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the 36 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (4 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 155.1 KB of code from outside its repository, most of it from next, path-to-regexp, @swc/helpers. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    HoverCardTrigger: [0.49, 0.95]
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
| [HoverCardTrigger](radix-ui-react-hover-card-hovercardtrigger.md) | @radix-ui/react-hover-card | React | 69.0 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has room for content in a link, a heading and room for content. Only HoverCardTrigger has a link that can react to focus. Not found in this one: what it is for. |
| [LayoutChrome](../rhodist-pilot-headlessui/playground-react-layoutchrome.md) | playground-react | React | 53.0 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has room for content in a link, a heading and a link. Only LayoutChrome has a main that can show content, and has room for content in a main and a link in a region. Not found in either: what it is for. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, has a link that can react to hover, and has a heading. Not found in this one: what it is for. |
| [MobileNav](../rhodist-pilot-bits-ui/docs-mobilenav.md) | docs | Svelte | 53.5 | Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a link that can react to hover, and has room for content. Only MobileNav has a heading that can show content, has an icon that can draw a picture, and has text. Not found in either: what it is for. |
| [RootLayout](../rhodist-pilot-headlessui/playground-react-rootlayout.md) | playground-react | React | 56.3 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has room for content in a link. Only RootLayout can work in a form, has a main that can show content, and has room for content in a main. Not found in either: what it is for. |
| [Link · naive-ui](../rhodist-pilot-naive-ui/naive-ui-link.md) | naive-ui | Vue | 76.7 | Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, has a link that can react to hover, and has a heading. Only Link · naive-ui has a link that can carry a label. Not found in this one: what it is for. |
