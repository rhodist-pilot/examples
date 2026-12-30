---
name: LinkSlottable
repository: rhodist-pilot/primitives
source: apps/ssr-testing/app/slot/client.tsx
framework: React
written or installed: written
owner: none
score: 55.54
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - input documentation
  - no known vulnerabilities
  - spacing tokens
  - state coverage
  - test existence
  - theme compatibility
  - translatable text
  - usage examples
  - usage guidance
very similar components:
  - LinkSlottable · @repo/ssr-testing
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# LinkSlottable

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LinkSlottable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["LinkSlottable"]{1.0000, 0.2400, 1.0000, 0.0000, 0.0000, 0.8571, 1.0000, 0.5000, 0.3333, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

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

#### Internationalization

- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. Update or replace them, critical ones first. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Slot.Slottable"] --> c["LinkSlottable"]
  c --> u0["Page"]
```

**Components built on LinkSlottable**

- [Page](repo-ssr-testing-apps-ssr-testing-app-slot-page-page.md)

## Similarity

```mermaid
quadrantChart
    title LinkSlottable
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LinkSlottable · repo/ssr-testing: [0.93, 0.50] radius: 8, color: #1a7f37
    LinkSlottable · repo/ssr-testing: [0.81, 0.50]
    SidebarSponsor: [0.70, 0.57]
    SidebarSponsorMobile: [0.70, 0.57]
    Link · repo/ssr-testing: [0.59, 0.53]
    Link · repo/ssr-testing: [0.59, 0.53]
    LinkBox.Link: [0.59, 0.91]
    TextLink: [0.58, 0.97]
    MenuLinkItem: [0.57, 0.97]
```

The most similar is LinkSlottable · @repo/ssr-testing. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [LinkSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-linkslottable.md) | @repo/ssr-testing | React | 55.5 | Both are links. Both can show content, have a link that can go somewhere, and have text in a link. | — |
| [SidebarSponsor](../rhodist-pilot-bits-ui/docs-sidebarsponsor.md) | docs | Svelte | 59.9 | Both are links. Both have a link that can go somewhere, and have text in a link. | Only this one can show content. Only SidebarSponsor has an icon that can draw a picture, and has a heading in a link and an icon in a link. |
| [SidebarSponsorMobile](../rhodist-pilot-bits-ui/docs-sidebarsponsormobile.md) | docs | Svelte | 59.9 | Both are links. Both have a link that can go somewhere, and have text in a link. | Only this one can show content. Only SidebarSponsorMobile has an icon that can draw a picture, and has a heading in a link and an icon in a link. |
| [Link · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 57.4 | Both are links. Both can show content, and have a link that can go somewhere. | Only this one has text in a link. Only Link · @repo/ssr-testing has a link that can show content. |
| [Link · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 57.4 | Both are links. Both can show content, and have a link that can go somewhere. | Only this one has text in a link. Only Link · @repo/ssr-testing has a link that can show content. |
| [LinkBox.Link](../rhodist-pilot-spark-web/spark-ui-components-linkbox-link.md) | @spark-ui/components | React | 80.0 | Both are links. Both can show content, and have a link that can go somewhere. | Only this one has text in a link. Only LinkBox.Link has a link that can show content. |
| [TextLink](../rhodist-pilot-spark-web/spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both are links. Both can show content, and have a link that can go somewhere. | Only this one has text in a link. Only TextLink has a link that can show content, and has room for content in a link. |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both are links. Both can show content, and have a link that can go somewhere. | Only this one has text in a link. Only MenuLinkItem can appear only sometimes, and has a link that can show content. |
