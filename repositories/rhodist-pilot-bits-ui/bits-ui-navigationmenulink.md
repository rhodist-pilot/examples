---
name: NavigationMenuLink
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/navigation-menu/components/navigation-menu-link.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 72.03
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
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NavigationMenuLink

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuLink
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NavigationMenuLink"]{1.0000, 1.0000, 0.7500, 0.1531, 0.0000, 0.7857, 0.9167, 1.0000, 0.5714, 1.0000, 1.0000, 1.0000}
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
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: id, ref, child, children, tabindex. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NavigationMenuLink"] --> u0["SsrIdsTest"]
```

**Components built on NavigationMenuLink**

- [SsrIdsTest](bits-ui-ssridstest.md)

## Similarity

```mermaid
quadrantChart
    title NavigationMenuLink
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuLink: [0.93, 0.50] radius: 8, color: #1a7f37
    HoverCardTrigger: [0.58, 0.46]
    RouterLink: [0.57, 0.63]
    ToolbarLink: [0.57, 0.38]
    Link · next: [0.54, 0.56]
    Breadcrumb.CurrentPage: [0.46, 0.61]
    Link · naive-ui: [0.45, 0.58]
    MobileLink: [0.44, 0.46]
    WaLightboxItem: [0.41, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [HoverCardTrigger](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardtrigger.md) | @radix-ui/react-hover-card | React | 69.8 | Both are links. Both have a link that can react to focus, react to hover, be pressed and show content. | Only this one has a link that can respond to keys, mark the current item and take focus. |
| [RouterLink](../vuejs-router/vue-router-routerlink.md) | vue-router | Vue | 79.7 | Both are links. Both have a link that can mark the current item, be pressed, show content and go somewhere. | Only this one has a link that can react to focus, respond to keys and react to hover. |
| [ToolbarLink](bits-ui-toolbarlink.md) | bits-ui | Svelte | 64.7 | Both are links. Both have a link that can respond to keys, take focus, show content and go somewhere. | Only this one has a link that can react to focus, react to hover and mark the current item. |
| [Link · next](../vercel-next-js/next-link.md) | next | React | 75.7 | Both are links. Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has a link that can react to focus, respond to keys and mark the current item. |
| [Breadcrumb.CurrentPage](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-currentpage.md) | @spark-ui/components | React | 78.4 | Both are links. Both have a link that can mark the current item, show content and go somewhere, and have room for content in a link. | Only this one has a link that can react to focus, respond to keys and react to hover. Only Breadcrumb.CurrentPage has a link that can be disabled. |
| [Link · naive-ui](../rhodist-pilot-naive-ui/naive-ui-link.md) | naive-ui | Vue | 76.7 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a link that can react to focus, respond to keys and react to hover. Only Link · naive-ui has a link that can carry a label. |
| [MobileLink](docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a link that can react to focus, respond to keys and react to hover. |
| [WaLightboxItem](../rhodist-pilot-webawesome/awesome-me-webawesome-walightboxitem.md) | @awesome.me/webawesome | Lit | 77.0 | Both are links. Both have a link that can respond to keys, take focus, show content and go somewhere. | Only this one has a link that can react to focus, react to hover and mark the current item. Only WaLightboxItem has a link that can open a popup and carry a label, and has text that can be hidden. |
