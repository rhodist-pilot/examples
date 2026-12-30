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
rhodist version: source-253f0ffe9790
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: bold, children, className, intent, underline, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
    Link · repo/ssr-testing: [0.79, 0.06]
    Link · repo/ssr-testing: [0.79, 0.06]
    LinkBox.Link: [0.79, 0.44]
    MenuLinkItem: [0.75, 0.56]
    RouterLinkStub: [0.75, 0.35]
    Breadcrumb.Link: [0.74, 0.43]
    MobileLink: [0.67, 0.26]
    A: [0.61, 0.17]
```

The most similar is Link · @repo/ssr-testing. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 57.4 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 57.4 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. |
| [LinkBox.Link](spark-ui-components-linkbox-link.md) | @spark-ui/components | React | 80.0 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. Only MenuLinkItem can appear only sometimes. |
| [RouterLinkStub](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) | @vue/test-utils | Vue | 74.8 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. Only RouterLinkStub can appear only sometimes. |
| [Breadcrumb.Link](spark-ui-components-breadcrumb-link.md) | @spark-ui/components | React | 79.4 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | — |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only MobileLink has a link that can be pressed. |
| [A](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only A has a link that can open somewhere else. |
