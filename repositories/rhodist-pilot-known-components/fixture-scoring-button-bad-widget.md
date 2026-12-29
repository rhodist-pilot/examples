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
rhodist version: source-104857db1256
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

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: data, isOpen, isClosed, clickHandler, oldProp, rawHtml. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: data, isOpen, isClosed, clickHandler, oldProp, rawHtml. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Shadow tokens.** Some shadows are hardcoded, so they won't change with the design system. Use design tokens for shadows. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 8 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: data, isOpen, isClosed, clickHandler, oldProp, rawHtml. Add a type to each one. _Effort: medium._

#### Security

- **Exposed data.** The component stores sensitive data where other code can read it. Keep it in memory or in the platform's protected storage. _Effort: medium._
- **Secrets in code.** The code contains a secret, such as a password or access key, that anyone reading it could use. Replace the secret with a new one, and keep it out of the code. _Effort: small._
- **Unsafe HTML.** The component displays HTML without cleaning it first, which could let an attacker add their own. Show plain text instead, or clean the HTML with a trusted sanitizer. _Effort: medium._
- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._
- **Valid roles.** Some elements declare a role that doesn't exist, so screen readers ignore it. Use a role the platform defines, or an element that already has that role. _Effort: small._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Code Quality

- **Debug leftovers.** The component contains 1 debugging statement left over from development. Remove it. _Effort: small._
- **Unfinished work.** The code contains 2 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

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
