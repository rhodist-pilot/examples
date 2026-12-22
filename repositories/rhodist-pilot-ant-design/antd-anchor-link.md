---
name: Anchor.Link
repository: rhodist-pilot/ant-design
source: components/anchor/AnchorLink.tsx
framework: React
written or installed: written
owner: none
score: 76.51
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - ssr compatibility
  - usage examples
  - usage guidance
  - validated urls
very similar components:
  - NzAnchorLink
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Anchor.Link

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Anchor.Link
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Anchor.Link"]{1.0000, 1.0000, 0.7778, 0.2143, 0.6462, 0.5000, 0.9875, 1.0000, 1.0000, 0.1667, 0.6250, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, prefixCls, href, target, title, className, replace, targetOffset. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 295.2 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 57899 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: title (slot). _Effort: large._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `AnchorLink.tsx:51`: React Hook useEffect has missing dependencies: 'unregisterLink', and 'registerLink'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Anchor.Link
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Anchor.Link: [0.93, 0.50] radius: 8, color: #1a7f37
    NzAnchorLink: [0.80, 0.48]
    Link: [0.67, 0.50]
    A: [0.58, 0.28]
    SidebarNavMainItems: [0.57, 0.29]
    MobileLink: [0.53, 0.38]
    RouterLink: [0.50, 0.55]
    GithubButton: [0.49, 0.37]
    WaBreadcrumbItem: [0.49, 0.54]
```

The most similar is NzAnchorLink. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzAnchorLink](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both are links. Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only NzAnchorLink has text that can show content, and has text in a link. |
| [Link](../rhodist-pilot-naive-ui/naive-ui-link.md) | naive-ui | Vue | 76.7 | Both are links. Both have a link that can carry a label, be pressed, show content and go somewhere. | Only this one can appear only sometimes, and has a link that can open somewhere else. Only Link has room for content in a link. |
| [A](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | Both are links. Both have a link that can open somewhere else, show content and go somewhere. | Only this one can appear only sometimes, and has a link that can carry a label and be pressed. Only A has room for content in a link. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both are links. Both have a link that can open somewhere else, show content and go somewhere. | Only this one has a link that can carry a label and be pressed, and has room for content. Only SidebarNavMainItems has text that can show content, and has text in a link. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can be pressed, show content and go somewhere. | Only this one can appear only sometimes, and has a link that can carry a label and open somewhere else. Only MobileLink has room for content in a link. |
| [RouterLink](../vuejs-router/vue-router-routerlink.md) | vue-router | Vue | 79.7 | Both are links. Both have a link that can be pressed, show content and go somewhere. | Only this one has a link that can carry a label and open somewhere else. Only RouterLink has a link that can mark the current item, and has room for content in a link. |
| [GithubButton](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-githubbutton.md) | ng-zorro-antd | Angular | 68.6 | Both are links. Both have a link that can open somewhere else, show content and go somewhere. | Only this one can appear only sometimes, and has a link that can carry a label and be pressed. Only GithubButton has a link that can be hidden and take focus, and has text that can be hidden. |
| [WaBreadcrumbItem](../rhodist-pilot-webawesome/awesome-me-webawesome-wabreadcrumbitem.md) | @awesome.me/webawesome | Lit | 78.8 | Both are links. Both have a link that can open somewhere else, show content and go somewhere. | Only this one has a link that can carry a label and be pressed. Only WaBreadcrumbItem has text that can be hidden and show content, and has a button that can show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
