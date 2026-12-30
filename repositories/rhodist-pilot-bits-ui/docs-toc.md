---
name: Toc
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/toc/toc.svelte
framework: Svelte
written or installed: written
owner: none
score: 60.71
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - import hygiene
  - input documentation
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Toc

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Toc
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Toc"]{1.0000, 0.7500, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: toc. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 109.4 KB of code from outside its repository, mostly from tailwind-merge, phosphor-svelte, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["List"] --> c["Toc"]
  p1["ScrollArea.Corner"] --> c
  p2["ScrollArea.Root"] --> c
  p3["ScrollArea.Scrollbar"] --> c
  p4["ScrollArea.Thumb"] --> c
  p5["ScrollArea.Viewport"] --> c
  p6["TocTree"] --> c
  c --> u0["DocPage"]
```

**Components built on Toc**

- [DocPage](docs-docpage.md)

## Similarity

```mermaid
quadrantChart
    title Toc
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Toc: [0.93, 0.50] radius: 8, color: #1a7f37
    TocTree: [0.71, 0.56]
    RouterLink: [0.48, 0.82]
    Breadcrumb.CurrentPage: [0.45, 0.80]
    MenuLinkItem: [0.33, 0.94]
    RouterLinkStub: [0.33, 0.73]
    Home: [0.32, 0.33]
    NavigationMenuLink: [0.31, 0.75]
    Link: [0.30, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TocTree](docs-toctree.md) | docs | Svelte | 64.1 | Both have a link that can mark the current item, show content and go somewhere, and have a link in a list item. | Only this one has text. Not found in this one: what it is for. |
| [RouterLink](../vuejs-router/vue-router-routerlink.md) | vue-router | Vue | 79.7 | Both can appear only sometimes, and have a link that can mark the current item, show content and go somewhere. | Only this one has a link in a list item, a list item in a list and a list. Only RouterLink has a link that can be pressed, and has room for content in a link. Not found in this one: what it is for. |
| [Breadcrumb.CurrentPage](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-currentpage.md) | @spark-ui/components | React | 78.4 | Both have a link that can mark the current item, show content and go somewhere. | Only this one can appear only sometimes, and has a link in a list item and a list item in a list. Only Breadcrumb.CurrentPage has a link that can be disabled, and has room for content in a link. Not found in this one: what it is for. |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both can appear only sometimes, and have a link that can show content and go somewhere. | Only this one has a link that can mark the current item, and has a link in a list item and a list item in a list. Only MenuLinkItem has a link. Not found in this one: what it is for. |
| [RouterLinkStub](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) | @vue/test-utils | Vue | 74.8 | Both can appear only sometimes, and have a link that can show content and go somewhere. | Only this one has a link that can mark the current item, and has a link in a list item and a list item in a list. Only RouterLinkStub has a link. Not found in this one: what it is for. |
| [Home](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) | playground-react | React | 50.3 | Both can appear only sometimes, and have a link that can show content and go somewhere. | Only this one has a link that can mark the current item, and has a list item in a list. Only Home has a link and an icon in text. Not found in either: what it is for. |
| [NavigationMenuLink](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenulink.md) | @radix-ui/react-navigation-menu | React | 75.6 | Both have a link that can mark the current item, show content and go somewhere. | Only this one can appear only sometimes, and has a link in a list item and a list item in a list. Only NavigationMenuLink has a link that can be pressed, and has a button that can respond to keys and show content. Not found in either: what it is for. |
| [Link](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 57.4 | Both have a link that can show content and go somewhere. | Only this one has a link that can mark the current item, and has a link in a list item and a list item in a list. Only Link has a link. Not found in this one: what it is for. |
