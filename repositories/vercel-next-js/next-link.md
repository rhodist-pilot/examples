---
name: Link
repository: vercel/next.js
source: dist/esm/client/link.js
framework: React
written or installed: installed
owner: none
score: 75.71
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - required input defaults
  - simple functions
  - small files
  - tree shakability
  - typed inputs
very similar components: none
component version: 16.2.11
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Link

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Link
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Link"]{1.0000, 1.0000, 0.5833, 0.0000, 0.4524, 0.6445, 1.0000, 1.0000, 0.8205, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: href, as, children, prefetch, passHref, replace, shallow, scroll, locale, onClick, onNavigate, onMouseEnter, onTouchStart, legacyBehavior, transitionTypes. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 59500 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: href, as, children, prefetch, passHref, replace, shallow, scroll, locale, onClick, onNavigate, onMouseEnter, onTouchStart, legacyBehavior, transitionTypes. _Effort: medium._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 92. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 380 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'href', 'passHref', 'shallow', 'locale', 'onMouseEnter', 'onTouchStart', 'transitionTypes', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Link"] --> u0["Layout"]
  c --> u1["LayoutChrome"]
  c --> u2["Page"]
```

**Components built on Link**

- [Layout](../rhodist-pilot-primitives/repo-ssr-testing-layout.md)
- [LayoutChrome](../rhodist-pilot-headlessui/playground-react-layoutchrome.md)
- [Page](../rhodist-pilot-headlessui/playground-react-page.md)

### Other versions in this audit

The organization also uses these versions of this component. Each is scored separately.

| Version | Where | Score |
| :--- | :--- | ---: |
| 16.2.2 | installed from vercel/next.js | 70.8 |

## Similarity

```mermaid
quadrantChart
    title Link
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Link · next: [0.93, 0.50] radius: 8, color: #1a7f37
    HoverCardTrigger: [0.69, 0.40]
    MobileLink: [0.67, 0.39]
    Layout: [0.67, 0.03]
    Link · naive-ui: [0.58, 0.52]
    RouterLink: [0.56, 0.57]
    TextLink: [0.54, 0.63]
    Page: [0.54, 0.03]
    NavigationMenuLink: [0.54, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [HoverCardTrigger](../rhodist-pilot-primitives/radix-ui-react-hover-card-hovercardtrigger.md) | @radix-ui/react-hover-card | React | 69.8 | Both are links. Both have a link that can react to hover, be pressed, show content and go somewhere. | Only this one has room for content in a link. Only HoverCardTrigger has a link that can react to focus. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, and has a link that can react to hover. |
| [Layout](../rhodist-pilot-primitives/repo-ssr-testing-layout.md) | @repo/ssr-testing | React | 41.8 | Both have a link that can react to hover, be pressed, show content and go somewhere. | Only Layout has a heading and room for content. Not found in Layout: what it is for. |
| [Link · naive-ui](../rhodist-pilot-naive-ui/naive-ui-link.md) | naive-ui | Vue | 76.7 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, and has a link that can react to hover. Only Link · naive-ui has a link that can carry a label, and has room for content. |
| [RouterLink](../vuejs-router/vue-router-routerlink.md) | vue-router | Vue | 79.7 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a link that can react to hover. Only RouterLink has a link that can mark the current item, and has room for content. |
| [TextLink](../rhodist-pilot-spark-web/spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, and has a link that can react to hover and be pressed. |
| [Page](../rhodist-pilot-headlessui/playground-react-page.md) | playground-react | React | 44.8 | Both have a link that can react to hover, be pressed, show content and go somewhere. | This one is a link and Page is text. Only Page has a heading that can show content, and has a heading in a list item and a link in a list item. |
| [NavigationMenuLink](../rhodist-pilot-bits-ui/bits-ui-navigationmenulink.md) | bits-ui | Svelte | 72.0 | Both are links. Both have a link that can react to hover, be pressed, show content and go somewhere. | Only NavigationMenuLink has a link that can react to focus, respond to keys and mark the current item. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
