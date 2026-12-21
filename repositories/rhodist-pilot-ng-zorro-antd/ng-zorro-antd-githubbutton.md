---
name: GithubButton
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/header/github-button.component.ts
framework: Angular
written or installed: written
owner: none
score: 68.62
findings:
  - component description
  - composed content
  - edge case coverage
  - error containment
  - import hygiene
  - loading state handling
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
  - validated urls
very similar components: none
component version: 0.0.0-NOT-USED
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# GithubButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title GithubButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["GithubButton"]{1.0000, 1.0000, 1.0000, 0.1000, 0.0000, 1.0000, 0.9167, 1.0000, 0.5000, 0.0000, 0.7500, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 8.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["GithubButton"] --> u0["Header"]
```

**Components built on GithubButton**

- [Header](ng-zorro-antd-header.md)

## Similarity

```mermaid
quadrantChart
    title GithubButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    GithubButton: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.56, 0.42]
    WaBreadcrumbItem: [0.54, 0.67]
    SidebarNavMainItems: [0.52, 0.42]
    Anchor.Link: [0.49, 0.63]
    Link · repo/ssr-testing: [0.46, 0.30]
    Link · repo/ssr-testing: [0.46, 0.30]
    LinkBox.Link: [0.46, 0.68]
    MenuLinkItem: [0.46, 0.81]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | Both are links. Both have a link that can open somewhere else, show content and go somewhere. | Only this one has a link that can be hidden and take focus, and has text that can be hidden. Only A has room for content in a link. |
| [WaBreadcrumbItem](../rhodist-pilot-webawesome/awesome-me-webawesome-wabreadcrumbitem.md) | @awesome.me/webawesome | Lit | 78.8 | Both are links. Both have a link that can open somewhere else, show content and go somewhere, and have text that can be hidden. | Only this one has a link that can be hidden and take focus. Only WaBreadcrumbItem has a button that can show content, has text that can show content, and has room for content in a link. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both are links. Both have a link that can open somewhere else, show content and go somewhere. | Only this one has a link that can be hidden and take focus, and has text that can be hidden. Only SidebarNavMainItems can appear only sometimes, has text that can show content, and has text in a link. |
| [Anchor.Link](../rhodist-pilot-ant-design/antd-anchor-link.md) | antd | React | 76.5 | Both are links. Both have a link that can open somewhere else, show content and go somewhere. | Only this one has a link that can be hidden and take focus, and has text that can be hidden. Only Anchor.Link can appear only sometimes, and has a link that can carry a label and be pressed. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 56.5 | Both are links. Both have a link that can show content and go somewhere. | Only this one has a link that can be hidden, take focus and open somewhere else. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 56.5 | Both are links. Both have a link that can show content and go somewhere. | Only this one has a link that can be hidden, take focus and open somewhere else. |
| [LinkBox.Link](../rhodist-pilot-spark-web/spark-ui-components-linkbox-link.md) | @spark-ui/components | React | 79.2 | Both are links. Both have a link that can show content and go somewhere. | Only this one has a link that can be hidden, take focus and open somewhere else. |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both are links. Both have a link that can show content and go somewhere. | Only this one has a link that can be hidden, take focus and open somewhere else. Only MenuLinkItem can appear only sometimes. |
