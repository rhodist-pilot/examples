---
name: TextLink
repository: rhodist-pilot/spark-web
source: packages/components/src/text-link/TextLink.tsx
framework: React
written or installed: written
owner: none
score: 83.53
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Link · @repo/ssr-testing
  - Link · @repo/ssr-testing
  - LinkBox.Link
  - MenuLinkItem
  - RouterLinkStub
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TextLink

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextLink
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TextLink"]{1.0000, 1.0000, 0.9445, 0.5982, 0.7000, 0.1667, 0.9167, 0.8819, 1.0000, 0.5714, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: bold, children, className, intent, underline, ref. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["TextLink"] --> u0["A11yCard"]
  c --> u1["A11yLinkBox"]
  c --> u2["A11yTextLink"]
  c --> u3["Breadcrumb.Link"]
  c --> u4["ComponentDecisionGuide"]
  c --> u5["ComponentGuide"]
```

**Components built on TextLink**

- [A11yCard](spark-a11ycard.md)
- [A11yLinkBox](spark-a11ylinkbox.md)
- [A11yTextLink](spark-a11ytextlink.md)
- [Breadcrumb.Link](spark-ui-components-breadcrumb-link.md)
- [ComponentDecisionGuide](spark-componentdecisionguide.md)
- [ComponentGuide](spark-componentguide.md)

## Similarity

```mermaid
quadrantChart
    title TextLink
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextLink: [0.93, 0.50] radius: 8, color: #1a7f37
    Link · repo/ssr-testing: [0.79, 0.05]
    Link · repo/ssr-testing: [0.79, 0.05]
    LinkBox.Link: [0.79, 0.43]
    MenuLinkItem: [0.75, 0.56]
    RouterLinkStub: [0.75, 0.35]
    Breadcrumb.Link: [0.74, 0.43]
    MobileLink: [0.67, 0.26]
    A: [0.61, 0.17]
```

The most similar is Link · @repo/ssr-testing. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 56.5 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 56.5 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. |
| [LinkBox.Link](spark-ui-components-linkbox-link.md) | @spark-ui/components | React | 79.2 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. Only MenuLinkItem can appear only sometimes. |
| [RouterLinkStub](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) | @vue/test-utils | Vue | 74.8 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. Only RouterLinkStub can appear only sometimes. |
| [Breadcrumb.Link](spark-ui-components-breadcrumb-link.md) | @spark-ui/components | React | 79.4 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | — |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only MobileLink has a link that can be pressed. |
| [A](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only A has a link that can open somewhere else. |
