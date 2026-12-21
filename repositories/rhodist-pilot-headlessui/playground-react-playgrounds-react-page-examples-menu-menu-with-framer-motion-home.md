---
name: Home
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/menu/menu-with-framer-motion.tsx
framework: React
written or installed: written
owner: none
score: 50.25
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - no debug output
  - no known vulnerabilities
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
rhodist version: source-42e1f44fabbe
---

# Home

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Home
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Home"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 0.7500, 0.3708, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 7 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 123 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Debug leftovers.** Remove the debug artifact. Debug output pollutes the console, risks leaking information, and signals unfinished work. _Effort: small._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["AnimatePresence"] --> c["Home"]
  p1["Item"] --> c
  p2["Menu"] --> c
  p3["Menu.Button"] --> c
  p4["Menu.Item"] --> c
  p5["Menu.Items"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Home: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuLinkItem: [0.49, 0.97]
    RouterLinkStub: [0.49, 0.91]
    Link · repo/ssr-testing: [0.45, 0.60]
    Link · repo/ssr-testing: [0.45, 0.60]
    LinkBox.Link: [0.45, 0.97]
    TextLink: [0.45, 0.97]
    A11yCard: [0.42, 0.66]
    A11yTextLink: [0.41, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both can appear only sometimes, and have a link that can show content and go somewhere. | Only this one has an icon in text and text. Not found in this one: what it is for. |
| [RouterLinkStub](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) | @vue/test-utils | Vue | 74.8 | Both can appear only sometimes, and have a link that can show content and go somewhere. | Only this one has an icon in text and text. Not found in this one: what it is for. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 56.5 | Both have a link that can show content and go somewhere. | Only this one can appear only sometimes, and has an icon in text. Not found in this one: what it is for. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 56.5 | Both have a link that can show content and go somewhere. | Only this one can appear only sometimes, and has an icon in text. Not found in this one: what it is for. |
| [LinkBox.Link](../rhodist-pilot-spark-web/spark-ui-components-linkbox-link.md) | @spark-ui/components | React | 79.2 | Both have a link that can show content and go somewhere. | Only this one can appear only sometimes, and has an icon in text. Not found in this one: what it is for. |
| [TextLink](../rhodist-pilot-spark-web/spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both have a link that can show content and go somewhere. | Only this one can appear only sometimes, and has an icon in text. Only TextLink has room for content in a link. Not found in this one: what it is for. |
| [A11yCard](../rhodist-pilot-spark-web/spark-a11ycard.md) | spark | React | 59.7 | Both have a link that can show content and go somewhere, and have text. | Only this one can appear only sometimes, and has a link and an icon in text. Only A11yCard has a button in a region, text in a region and room for content in a link. Not found in this one: what it is for. |
| [A11yTextLink](../rhodist-pilot-spark-web/spark-a11ytextlink.md) | spark | React | 54.6 | Both can appear only sometimes, and have a link that can show content and go somewhere. | Only this one has a link and an icon in text. Only A11yTextLink has text that can show content, and has text in a region and room for content in a link. Not found in this one: what it is for. |
