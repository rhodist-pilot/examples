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
rhodist version: source-253f0ffe9790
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

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, prefixCls, href, target, title, className, replace, targetOffset. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 295.2 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 57.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: title (slot). Rename them to match. _Effort: large._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `AnchorLink.tsx:51`: React Hook useEffect has missing dependencies: 'unregisterLink', and 'registerLink'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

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
