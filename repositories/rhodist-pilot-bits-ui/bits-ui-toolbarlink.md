---
name: ToolbarLink
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/toolbar/components/toolbar-link.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 64.71
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
  - validated urls
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ToolbarLink

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToolbarLink
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ToolbarLink"]{1.0000, 1.0000, 0.3667, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.2000, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, href, child, ref, id. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: children, href, child, ref, id. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title ToolbarLink
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToolbarLink: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuLink: [0.57, 0.62]
    WaLightboxItem: [0.53, 0.71]
    TextLink: [0.51, 0.81]
    Breadcrumb.Link: [0.49, 0.74]
    MenuLinkItem: [0.49, 0.87]
    RouterLinkStub: [0.49, 0.67]
    MobileLink: [0.47, 0.58]
    Link: [0.47, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenuLink](bits-ui-navigationmenulink.md) | bits-ui | Svelte | 72.0 | Both are links. Both have a link that can respond to keys, take focus, show content and go somewhere. | Only NavigationMenuLink has a link that can react to focus, react to hover and mark the current item. |
| [WaLightboxItem](../rhodist-pilot-webawesome/awesome-me-webawesome-walightboxitem.md) | @awesome.me/webawesome | Lit | 77.0 | Both are links. Both have a link that can respond to keys, take focus, show content and go somewhere. | Only this one can appear only sometimes, and has room for content. Only WaLightboxItem has a link that can open a popup and carry a label, and has text that can be hidden. |
| [TextLink](../rhodist-pilot-spark-web/spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, and has a link that can respond to keys and take focus. |
| [Breadcrumb.Link](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-link.md) | @spark-ui/components | React | 79.4 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, and has a link that can respond to keys and take focus. |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both are links. Both can appear only sometimes, and have a link that can show content and go somewhere. | Only this one has a link that can respond to keys and take focus, and has room for content in a link. |
| [RouterLinkStub](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) | @vue/test-utils | Vue | 74.8 | Both are links. Both can appear only sometimes, and have a link that can show content and go somewhere. | Only this one has a link that can respond to keys and take focus, and has room for content in a link. |
| [MobileLink](docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, and has a link that can respond to keys and take focus. Only MobileLink has a link that can be pressed. |
| [Link](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 57.4 | Both are links. Both have a link that can show content and go somewhere. | Only this one has a link that can respond to keys and take focus, and has room for content in a link. |
