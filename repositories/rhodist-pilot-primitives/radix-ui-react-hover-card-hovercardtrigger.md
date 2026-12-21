---
name: HoverCardTrigger
repository: rhodist-pilot/primitives
source: packages/react/hover-card/src/hover-card.tsx
framework: React
written or installed: written
owner: none
score: 69
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# HoverCardTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title HoverCardTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["HoverCardTrigger"]{1.0000, 1.0000, 0.8000, 0.0714, 0.4000, 0.5000, 0.9947, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeHoverCard. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 10 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **File size.** The component is 319 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `hover-card.tsx:361`: Using a spread operator here creates a new object unnecessarily.

### Impact

```mermaid
flowchart LR
  p0["PopperPrimitive.Anchor"] --> c["HoverCardTrigger"]
  p1["Primitive.a"] --> c
```

## Similarity

```mermaid
quadrantChart
    title HoverCardTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    HoverCardTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    Link · next: [0.69, 0.61]
    NavigationMenuLink: [0.58, 0.55]
    MobileLink: [0.53, 0.51]
    Layout: [0.49, 0.05]
    MenuLinkItem: [0.49, 0.80]
    RouterLinkStub: [0.49, 0.60]
    Link · repo/ssr-testing: [0.47, 0.29]
    Link · repo/ssr-testing: [0.47, 0.29]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Link · next](../vercel-next-js/next-link.md) | next | React | 75.7 | Both are links. Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has a link that can react to focus. Only Link · next has room for content in a link. |
| [NavigationMenuLink](../rhodist-pilot-bits-ui/bits-ui-navigationmenulink.md) | bits-ui | Svelte | 72.0 | Both are links. Both have a link that can react to focus, react to hover, be pressed and show content. | Only NavigationMenuLink has a link that can respond to keys, mark the current item and take focus. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can be pressed, show content and go somewhere. | Only this one can appear only sometimes, and has a link that can react to focus and react to hover. Only MobileLink has room for content in a link. |
| [Layout](repo-ssr-testing-layout.md) | @repo/ssr-testing | React | 41.8 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has a link that can react to focus. Only Layout has room for content in a link, a heading and room for content. Not found in Layout: what it is for. |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both are links. Both can appear only sometimes, and have a link that can show content and go somewhere. | Only this one has a link that can react to focus, react to hover and be pressed. |
| [RouterLinkStub](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) | @vue/test-utils | Vue | 74.8 | Both are links. Both can appear only sometimes, and have a link that can show content and go somewhere. | Only this one has a link that can react to focus, react to hover and be pressed. |
| [Link · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 56.5 | Both are links. Both have a link that can show content and go somewhere. | Only this one has a link that can react to focus, react to hover and be pressed. |
| [Link · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 56.5 | Both are links. Both have a link that can show content and go somewhere. | Only this one has a link that can react to focus, react to hover and be pressed. |
