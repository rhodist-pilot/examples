---
name: Breadcrumb.CurrentPage
repository: rhodist-pilot/spark-web
source: packages/components/src/breadcrumb/BreadcrumbCurrentPage.tsx
framework: React
written or installed: written
owner: none
score: 78.43
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - interaction tests
  - keyboard operability
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Breadcrumb.CurrentPage

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Breadcrumb.CurrentPage
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Breadcrumb.CurrentPage"]{0.8800, 1.0000, 0.8889, 0.5625, 0.5385, 0.1667, 1.0000, 0.8819, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 8.5 KB of code from outside its repository, mostly from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-compose-refs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: asChild, className, ref, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Breadcrumb.CurrentPage"] --> u0["A11yBreadcrumb"]
  c --> u1["ComponentDecisionGuide"]
```

**Components built on Breadcrumb.CurrentPage**

- [A11yBreadcrumb](spark-a11ybreadcrumb.md)
- [ComponentDecisionGuide](spark-componentdecisionguide.md)

## Similarity

```mermaid
quadrantChart
    title Breadcrumb.CurrentPage
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Breadcrumb.CurrentPage: [0.93, 0.50] radius: 8, color: #1a7f37
    RouterLink: [0.64, 0.52]
    TextLink: [0.52, 0.59]
    Breadcrumb.Link: [0.50, 0.52]
    MobileLink: [0.49, 0.35]
    Link · repo/ssr-testing: [0.47, 0.15]
    Link · repo/ssr-testing: [0.47, 0.15]
    LinkBox.Link: [0.47, 0.53]
    A: [0.47, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RouterLink](../vuejs-router/vue-router-routerlink.md) | vue-router | Vue | 79.7 | Both are links. Both have a link that can mark the current item, show content and go somewhere, and have room for content in a link. | Only this one has a link that can be disabled. Only RouterLink can appear only sometimes, has a link that can be pressed, and has room for content. |
| [TextLink](spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only this one has a link that can mark the current item and be disabled. |
| [Breadcrumb.Link](spark-ui-components-breadcrumb-link.md) | @spark-ui/components | React | 79.4 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only this one has a link that can mark the current item and be disabled. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only this one has a link that can mark the current item and be disabled. Only MobileLink has a link that can be pressed. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 57.4 | Both are links. Both have a link that can show content and go somewhere. | Only this one has a link that can mark the current item and be disabled, and has room for content in a link. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 57.4 | Both are links. Both have a link that can show content and go somewhere. | Only this one has a link that can mark the current item and be disabled, and has room for content in a link. |
| [LinkBox.Link](spark-ui-components-linkbox-link.md) | @spark-ui/components | React | 80.0 | Both are links. Both have a link that can show content and go somewhere. | Only this one has a link that can mark the current item and be disabled, and has room for content in a link. |
| [A](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only this one has a link that can mark the current item and be disabled. Only A has a link that can open somewhere else. |
