---
name: Breadcrumb.Link
repository: rhodist-pilot/spark-web
source: packages/components/src/breadcrumb/BreadcrumbLink.tsx
framework: React
written or installed: written
owner: none
score: 79.4
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - validated urls
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Breadcrumb.Link

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Breadcrumb.Link
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Breadcrumb.Link"]{1.0000, 0.9286, 0.5625, 0.7000, 0.1667, 1.0000, 0.8819, 0.5714, 0.7500, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 8.5 KB of code from outside its repository, mostly from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-compose-refs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: asChild, className, href, ref, bold, intent, underline. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["TextLink"] --> c["Breadcrumb.Link"]
  c --> u0["A11yBreadcrumb"]
  c --> u1["ComponentDecisionGuide"]
```

**Components built on Breadcrumb.Link**

- [A11yBreadcrumb](spark-a11ybreadcrumb.md)
- [ComponentDecisionGuide](spark-componentdecisionguide.md)

## Similarity

```mermaid
quadrantChart
    title Breadcrumb.Link
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Breadcrumb.Link: [0.93, 0.50] radius: 8, color: #1a7f37
    TextLink: [0.74, 0.57]
    Link · repo/ssr-testing: [0.69, 0.13]
    Link · repo/ssr-testing: [0.69, 0.13]
    LinkBox.Link: [0.69, 0.51]
    MenuLinkItem: [0.67, 0.63]
    RouterLinkStub: [0.67, 0.42]
    MobileLink: [0.62, 0.33]
    A: [0.58, 0.24]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextLink](spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | — |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 57.4 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 57.4 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. |
| [LinkBox.Link](spark-ui-components-linkbox-link.md) | @spark-ui/components | React | 80.0 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. Only MenuLinkItem can appear only sometimes. |
| [RouterLinkStub](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) | @vue/test-utils | Vue | 74.8 | Both are links. Both have a link that can show content and go somewhere. | Only this one has room for content in a link. Only RouterLinkStub can appear only sometimes. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only MobileLink has a link that can be pressed. |
| [A](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only A has a link that can open somewhere else. |
