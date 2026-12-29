---
name: NavigationMenuLink
repository: rhodist-pilot/primitives
source: packages/react/navigation-menu/src/navigation-menu.tsx
framework: React
written or installed: written
owner: none
score: 75.59
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.4.1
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["NavigationMenuLink"]{1.0000, 1.0000, 0.8333, 0.0714, 0.7692, 0.5000, 0.6333, 1.0000, 0.6667, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: active, onSelect, \_\_scopeNavigationMenu. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 34.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **File size.** The component is 1118 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 26 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `navigation-menu.tsx:771`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FocusGroupItem"] --> c["NavigationMenuLink"]
  p1["Primitive.a"] --> c
  p2["Primitive.button"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NavigationMenuLink
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuLink · radix-ui/react-navigation-menu: [0.93, 0.50] radius: 8, color: #1a7f37
    RouterLink: [0.43, 0.57]
    Breadcrumb.CurrentPage: [0.32, 0.55]
    App: [0.32, 0.12]
    TocTree: [0.31, 0.31]
    Toc: [0.31, 0.25]
    NavigationMenuLink · bits-ui: [0.31, 0.44]
    MobileLink: [0.30, 0.40]
    NzFloatButton: [0.30, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RouterLink](../vuejs-router/vue-router-routerlink.md) | vue-router | Vue | 79.7 | Both have a link that can mark the current item, be pressed, show content and go somewhere. | Only this one can appear elsewhere on the page, and has a button that can respond to keys and show content. Only RouterLink can appear only sometimes, and has room for content in a link and room for content. Not found in this one: what it is for. |
| [Breadcrumb.CurrentPage](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-currentpage.md) | @spark-ui/components | React | 78.4 | Both have a link that can mark the current item, show content and go somewhere. | Only this one has a link that can be pressed, and has a button that can respond to keys and show content. Only Breadcrumb.CurrentPage has a link that can be disabled, and has room for content in a link. Not found in this one: what it is for. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-dialog-dialog-scroll-issue-app.md) | playground-react | React | 52.7 | Both can appear elsewhere on the page, have a link that can be pressed and go somewhere, and have a button that can be pressed. | Only this one has a link that can mark the current item and show content, and has a button that can respond to keys. Only App can appear only sometimes, has a button that can react to focus, and has text. Not found in either: what it is for. |
| [TocTree](../rhodist-pilot-bits-ui/docs-toctree.md) | docs | Svelte | 64.1 | Both have a link that can mark the current item, show content and go somewhere. | Only this one has a link that can be pressed, and has a button that can respond to keys and show content. Only TocTree can appear only sometimes, and has a link in a list item and a list item in a list. Not found in this one: what it is for. |
| [Toc](../rhodist-pilot-bits-ui/docs-toc.md) | docs | Svelte | 60.7 | Both have a link that can mark the current item, show content and go somewhere. | Only this one has a link that can be pressed, and has a button that can respond to keys and show content. Only Toc can appear only sometimes, and has a link in a list item and a list item in a list. Not found in either: what it is for. |
| [NavigationMenuLink · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenulink.md) | bits-ui | Svelte | 72.0 | Both have a link that can mark the current item, be pressed, show content and go somewhere. | Only this one can appear elsewhere on the page, and has a button that can respond to keys and show content. Only NavigationMenuLink · bits-ui has a link that can react to focus, respond to keys and react to hover. Not found in this one: what it is for. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both have a link that can be pressed, show content and go somewhere. | Only this one has a link that can mark the current item, and has a button that can respond to keys and show content. Only MobileLink has room for content in a link. Not found in this one: what it is for. |
| [NzFloatButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzfloatbutton.md) | ng-zorro-antd | Angular | 68.9 | Both have a link that can be pressed, show content and go somewhere, and have a button that can show content. | Only this one can appear elsewhere on the page, has a link that can mark the current item, and has a button that can respond to keys. Only NzFloatButton can carry a label, has a link that can open somewhere else, and has text that can show content. Not found in either: what it is for. |
