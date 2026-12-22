---
name: FloatingPortalLite
repository: mui/base-ui
source: utils/FloatingPortalLite.mjs
framework: React
written or installed: installed
author: MUI Team
score: 71.69
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input documentation
  - required input defaults
  - typed inputs
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# FloatingPortalLite

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FloatingPortalLite
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FloatingPortalLite"]{1.0000, 0.6000, 0.0000, 0.8572, 0.9167, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, container, className, render, style. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'children', 'container', 'className', 'render', 'style', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: children, container, className, render, style. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 29054 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `FloatingPortalLite.mjs:16`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `FloatingPortalLite.mjs:17`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `FloatingPortalLite.mjs:18`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["FloatingPortalLite"] --> u0["PreviewCardPortal"]
  c --> u1["ToastPortal"]
  c --> u2["TooltipPortal"]
```

**Components built on FloatingPortalLite**

- [PreviewCardPortal](base-ui-react-previewcardportal.md)
- [ToastPortal](base-ui-react-toastportal.md)
- [TooltipPortal](base-ui-react-tooltipportal.md)

## Similarity

```mermaid
quadrantChart
    title FloatingPortalLite
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FloatingPortalLite: [0.93, 0.50] radius: 8, color: #1a7f37
    HoistFormFields: [0.55, 0.37]
    LoadingBarProvider: [0.55, 0.35]
    NzCommentAction: [0.55, 0.55]
    ExposedDropdownMenuBox: [0.55, 0.77]
    NavigationMenuContent: [0.55, 0.75]
    Notifications: [0.55, 0.55]
    Scrim: [0.55, 0.38]
    Announce: [0.54, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [HoistFormFields](../rhodist-pilot-headlessui/headlessui-react-hoistformfields.md) | @headlessui/react | React | 64.1 | Both can appear elsewhere on the page and appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [LoadingBarProvider](../rhodist-pilot-naive-ui/naive-ui-loadingbarprovider.md) | naive-ui | Vue | 62.8 | Both can appear elsewhere on the page and appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [NzCommentAction](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcommentaction.md) | ng-zorro-antd | Angular | 74.5 | Both can appear elsewhere on the page and appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [ExposedDropdownMenuBox](../compose-material3/material3-exposeddropdownmenubox.md) | material3 | Jetpack Compose | 87.8 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for. Not found in ExposedDropdownMenuBox: what it is for and what it is made of. |
| [NavigationMenuContent](base-ui-react-navigationmenucontent.md) | @base-ui/react | React | 86.9 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for. Not found in NavigationMenuContent: what it is for and what it is made of. |
| [Notifications](../react-component-notification/rc-component-notification-notifications.md) | @rc-component/notification | React | 74.4 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for. Not found in Notifications: what it is for and what it is made of. |
| [Scrim](../compose-material3/material3-commonmain-androidx-compose-material3-modalbottomsheet-scrim.md) | material3 | Jetpack Compose | 64.8 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for. Not found in Scrim: what it is for and what it is made of. |
| [Announce](../rhodist-pilot-primitives/radix-ui-react-announce-announce.md) | @radix-ui/react-announce | React | 78.2 | Both can appear elsewhere on the page and appear only sometimes, and have room for content. | Only Announce can show content. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
