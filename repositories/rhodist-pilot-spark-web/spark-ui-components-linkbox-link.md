---
name: LinkBox.Link
repository: rhodist-pilot/spark-web
source: packages/components/src/link-box/LinkBoxLink.tsx
framework: React
written or installed: written
owner: none
score: 79.2
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - usage examples
  - visual regression baseline
very similar components:
  - Link · @repo/ssr-testing
  - Link · @repo/ssr-testing
  - MenuLinkItem
  - RouterLinkStub
  - TextLink
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# LinkBox.Link

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LinkBox.Link
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["LinkBox.Link"]{1.0000, 1.0000, 0.8333, 0.5000, 0.7000, 0.1667, 1.0000, 0.8819, 0.3333, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 8.5 KB of code from outside its repository, most of it from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-compose-refs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: asChild, className, ref. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 2 found. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["LinkBox.Link"] --> u0["A11yCard"]
  c --> u1["A11yLinkBox"]
```

**Components built on LinkBox.Link**

- [A11yCard](spark-a11ycard.md)
- [A11yLinkBox](spark-a11ylinkbox.md)

## Similarity

```mermaid
quadrantChart
    title LinkBox.Link
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LinkBox.Link: [0.93, 0.50] radius: 8, color: #1a7f37
    Link · repo/ssr-testing: [0.84, 0.12]
    Link · repo/ssr-testing: [0.84, 0.12]
    MenuLinkItem: [0.80, 0.63]
    RouterLinkStub: [0.80, 0.43]
    TextLink: [0.79, 0.57]
    Breadcrumb.Link: [0.69, 0.50]
    MobileLink: [0.62, 0.34]
    LinkSlottable: [0.59, 0.11]
```

The most similar is Link · @repo/ssr-testing. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 56.5 | Both are links. Both have a link that can show content and go somewhere. | — |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 56.5 | Both are links. Both have a link that can show content and go somewhere. | — |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both are links. Both have a link that can show content and go somewhere. | Only MenuLinkItem can appear only sometimes. |
| [RouterLinkStub](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) | @vue/test-utils | Vue | 74.8 | Both are links. Both have a link that can show content and go somewhere. | Only RouterLinkStub can appear only sometimes. |
| [TextLink](spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both are links. Both have a link that can show content and go somewhere. | Only TextLink has room for content in a link. |
| [Breadcrumb.Link](spark-ui-components-breadcrumb-link.md) | @spark-ui/components | React | 79.4 | Both are links. Both have a link that can show content and go somewhere. | Only Breadcrumb.Link has room for content in a link. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can show content and go somewhere. | Only MobileLink has a link that can be pressed, and has room for content in a link. |
| [LinkSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-linkslottable.md) | @repo/ssr-testing | React | 55.5 | Both are links. Both can show content, and have a link that can go somewhere. | Only this one has a link that can show content. Only LinkSlottable has text in a link. |
