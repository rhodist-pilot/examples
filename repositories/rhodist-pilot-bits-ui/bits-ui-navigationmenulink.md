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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, child, children, tabindex. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    HoverCardTrigger: [0.58, 0.45]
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
| [HoverCardTrigger](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardtrigger.md) | @radix-ui/react-hover-card | React | 69.0 | Both are links. Both have a link that can react to focus, react to hover, be pressed and show content. | Only this one has a link that can respond to keys, mark the current item and take focus. |
| [RouterLink](../vuejs-router/vue-router-routerlink.md) | vue-router | Vue | 79.7 | Both are links. Both have a link that can mark the current item, be pressed, show content and go somewhere. | Only this one has a link that can react to focus, respond to keys and react to hover. |
| [ToolbarLink](bits-ui-toolbarlink.md) | bits-ui | Svelte | 64.7 | Both are links. Both have a link that can respond to keys, take focus, show content and go somewhere. | Only this one has a link that can react to focus, react to hover and mark the current item. |
| [Link · next](../vercel-next-js/next-link.md) | next | React | 75.7 | Both are links. Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has a link that can react to focus, respond to keys and mark the current item. |
| [Breadcrumb.CurrentPage](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-currentpage.md) | @spark-ui/components | React | 78.4 | Both are links. Both have a link that can mark the current item, show content and go somewhere, and have room for content in a link. | Only this one has a link that can react to focus, respond to keys and react to hover. Only Breadcrumb.CurrentPage has a link that can be disabled. |
| [Link · naive-ui](../rhodist-pilot-naive-ui/naive-ui-link.md) | naive-ui | Vue | 76.7 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a link that can react to focus, respond to keys and react to hover. Only Link · naive-ui has a link that can carry a label. |
| [MobileLink](docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a link that can react to focus, respond to keys and react to hover. |
| [WaLightboxItem](../rhodist-pilot-webawesome/awesome-me-webawesome-walightboxitem.md) | @awesome.me/webawesome | Lit | 77.0 | Both are links. Both have a link that can respond to keys, take focus, show content and go somewhere. | Only this one has a link that can react to focus, react to hover and mark the current item. Only WaLightboxItem has a link that can open a popup and carry a label, and has text that can be hidden. |
