---
name: Link
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/slot/client.tsx
framework: React
written or installed: written
owner: none
score: 57.36
findings:
  - changelog
  - component description
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input documentation
  - no known vulnerabilities
  - spacing tokens
  - state coverage
  - test existence
  - theme compatibility
  - usage examples
  - usage guidance
very similar components:
  - Link · @repo/ssr-testing
  - LinkBox.Link
  - MenuLinkItem
  - RouterLinkStub
  - TextLink
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Link

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Link
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Link"]{1.0000, 0.2400, 1.0000, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: asChild. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 4 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. Update or replace them, critical ones first. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["Link"] --> u0["Page"]
```

**Components built on Link**

- [Page](repo-ssr-testing-apps-ssr-testing-app-slot-page-page.md)

## Similarity

```mermaid
quadrantChart
    title Link
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Link · repo/ssr-testing: [0.93, 0.50] radius: 8, color: #1a7f37
    Link · repo/ssr-testing: [0.84, 0.50]
    LinkBox.Link: [0.84, 0.88]
    MenuLinkItem: [0.80, 0.97]
    RouterLinkStub: [0.80, 0.79]
    TextLink: [0.79, 0.94]
    Breadcrumb.Link: [0.69, 0.87]
    MobileLink: [0.62, 0.70]
    LinkSlottable: [0.59, 0.47]
```

The most similar is Link · @repo/ssr-testing. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Link · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 57.4 | Both are links. Both have a link that can show content and go somewhere. | — |
| [LinkBox.Link](../rhodist-pilot-spark-web/spark-ui-components-linkbox-link.md) | @spark-ui/components | React | 80.0 | Both are links. Both have a link that can show content and go somewhere. | — |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both are links. Both have a link that can show content and go somewhere. | Only MenuLinkItem can appear only sometimes. |
| [RouterLinkStub](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) | @vue/test-utils | Vue | 74.8 | Both are links. Both have a link that can show content and go somewhere. | Only RouterLinkStub can appear only sometimes. |
| [TextLink](../rhodist-pilot-spark-web/spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both are links. Both have a link that can show content and go somewhere. | Only TextLink has room for content in a link. |
| [Breadcrumb.Link](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-link.md) | @spark-ui/components | React | 79.4 | Both are links. Both have a link that can show content and go somewhere. | Only Breadcrumb.Link has room for content in a link. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can show content and go somewhere. | Only MobileLink has a link that can be pressed, and has room for content in a link. |
| [LinkSlottable](repo-ssr-testing-apps-ssr-testing-app-slot-client-linkslottable.md) | @repo/ssr-testing | React | 55.5 | Both are links. Both can show content, and have a link that can go somewhere. | Only this one has a link that can show content. Only LinkSlottable has text in a link. |
