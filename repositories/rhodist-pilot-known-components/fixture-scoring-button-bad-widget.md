---
name: Widget
repository: rhodist-pilot/known-components
source: scoring-button-bad/src/widget.jsx
framework: React
written or installed: written
owner: none
score: 33.44
findings:
  - border tokens
  - changelog
  - color tokens
  - component description
  - composed content
  - edge case coverage
  - element access
  - few hardcoded values
  - few todos
  - input documentation
  - keyboard operability
  - labels from page
  - no debug output
  - no exposed storage
  - no hardcoded secrets
  - no raw markup
  - required input defaults
  - semantic elements
  - shadow tokens
  - spacing tokens
  - ssr compatibility
  - state coverage
  - style overrides
  - test existence
  - theme compatibility
  - translatable text
  - tree shakability
  - typed inputs
  - typography tokens
  - usage examples
  - usage guidance
  - valid roles
  - validated urls
very similar components: none
component version: 0.3.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Widget

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Widget
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Widget"]{0.5263, 0.0756, 0.2500, 0.0000, 0.0000, 0.6667, 0.8000, 1.0000, 0.6667, 0.0000, 0.0000, 0.4348}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: data, isOpen, isClosed, clickHandler, oldProp, rawHtml. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'data', 'isOpen', 'isClosed', 'clickHandler', 'oldProp', 'rawHtml', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Shadow tokens.** Replace hardcoded shadow values with elevation tokens so depth reads coherently across the system. _Effort: small._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Typography tokens.** Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (8 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: data, isOpen, isClosed, clickHandler, oldProp, rawHtml. _Effort: medium._

#### Security

- **Protected storage.** Keep sensitive values out of storage other code can read: browser storage on the web, unprotected preferences on a device. Use the platform's protected store, or keep them in memory. _Effort: medium._
- **Hardcoded secrets.** Remove hardcoded secrets, API keys and tokens from source. Read them from environment configuration or a secrets manager instead. _Effort: small._
- **Raw markup.** Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. _Effort: medium._
- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._
- **Valid roles.** Replace each role the platform does not define with one it does, or use the element that already has that role. _Effort: small._
- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Code Quality

- **Debug leftovers.** Remove the debug artifact. Debug output pollutes the console, risks leaking information, and signals unfinished work. _Effort: small._
- **Deferred work.** Resolve or file issues for the 2 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Widget
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Widget: [0.93, 0.50] radius: 8, color: #1a7f37
    DocsPager: [0.49, 0.97]
    NzBreadCrumb: [0.45, 0.97]
    LinkSlottable · repo/ssr-testing: [0.42, 0.87]
    LinkSlottable · repo/ssr-testing: [0.42, 0.87]
    ComponentMeta: [0.41, 0.84]
    Page: [0.40, 0.83]
    A11yTextLink: [0.38, 0.85]
    MobileLink: [0.35, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DocsPager](../rhodist-pilot-bits-ui/docs-docspager.md) | docs | Svelte | 61.6 | Both have a link that can go somewhere, and have text that can show content. | Only this one can be pressed. Only DocsPager can appear only sometimes. Not found in either: what it is for. |
| [NzBreadCrumb](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzbreadcrumb.md) | ng-zorro-antd | Angular | 77.7 | Both can be pressed, have a link that can go somewhere, and have text that can show content. | Only NzBreadCrumb can appear only sometimes, has a link that can show content, and has room for content in text. Not found in either: what it is for. |
| [LinkSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-linkslottable.md) | @repo/ssr-testing | React | 55.5 | Both can show content, have a link that can go somewhere, and have text. | Only this one can be pressed, and has text that can show content. Not found in this one: what it is for. |
| [LinkSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-linkslottable.md) | @repo/ssr-testing | React | 55.5 | Both can show content, have a link that can go somewhere, and have text. | Only this one can be pressed, and has text that can show content. Not found in this one: what it is for. |
| [ComponentMeta](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-componentmeta.md) | ng-zorro-antd | Angular | 53.8 | Both can be pressed, have a link that can go somewhere, and have text that can show content. | Only ComponentMeta has a link that can open somewhere else. Not found in either: what it is for. |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-page-page.md) | @repo/ssr-testing | React | 53.0 | Both can be pressed, have a link that can go somewhere, and have text that can show content. | Only Page has a link that can show content, and has a button that can show content. Not found in either: what it is for. |
| [A11yTextLink](../rhodist-pilot-spark-web/spark-a11ytextlink.md) | spark | React | 54.6 | Both have a link that can go somewhere, and have text that can show content. | Only this one can be pressed. Only A11yTextLink can appear only sometimes, has a link that can show content, and has room for content in a link. Not found in this one: what it is for. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both can be pressed and show content, and have a link that can go somewhere. | Only this one has text that can show content. Only MobileLink has a link that can show content, and has room for content in a link. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
