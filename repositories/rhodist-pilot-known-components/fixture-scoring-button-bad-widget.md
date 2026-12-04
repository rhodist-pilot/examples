---
component: rhodist-pilot/known-components#scoring-button-bad/src/widget.jsx:Widget
name: Widget
repository: rhodist-pilot/known-components
origin: written
owner: null
ownerSource: null
version: 0.3.1
score: 33.44
dimensions:
  accessibility: 0.5263
  api-design: 0.25
  code-quality: 0.8
  composition: 0
  dependencies: 1
  documentation: 0
  i18n: 0.6667
  performance: 0.6667
  resilience: 0
  security: 0.4348
  testing: 0
  token-compliance: 0.0756
  versioning: null
findings: 31
failing:
  - border-tokens
  - changelog
  - color-tokens
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-todos
  - input-documentation
  - keyboard-operability
  - labels-from-page
  - no-debug-output
  - no-exposed-storage
  - no-hardcoded-secrets
  - no-raw-markup
  - required-input-defaults
  - semantic-elements
  - shadow-tokens
  - spacing-tokens
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - test-existence
  - theme-compatibility
  - tree-shakability
  - typed-inputs
  - typography-tokens
  - usage-examples
  - usage-guidance
  - valid-roles
  - validated-urls
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Elevation/DropShadow/DropShadowItemView.swift:DropShadowItemView
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/client.tsx:LinkButton
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/server.tsx:LinkButton
  - ant-design/ant-design#components/date-picker/PickerButton.tsx:PickerButton
  - ant-design/ant-design#components/color-picker/components/PanelPresets.tsx:PanelPresets
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 6b2244849f80
---

# Widget

[← all components](../../README.md) · 33.4 · react · rhodist-pilot/known-components

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Widget
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Widget"]{0.526, 0.076, 0.250, 0.000, 0.000, 0.667, 0.800, 1.000, 0.667, 0.000, 0.000, 0.435}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 6 | 53%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 7 | 8%, below threshold |
| API Design | 0.10 | 70% | 1 of 3 | 25%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 4 of 6 | 80% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 3 of 7 | 43%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded border properties with border tokens. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: data, isOpen, isClosed, clickHandler, oldProp, rawHtml. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there; in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. |
| Debug leftovers | Code Quality | 0% | The component ships no debugging output. | Remove the 1 debug artifact(s). They pollute the console, risk leaking information, and signal unfinished work. |
| Protected storage | Security | 0% | The component keeps no sensitive data where other scripts can read it. | Keep sensitive values out of storage other code can read: browser storage on the web, unprotected preferences on a device. Use the platform's protected store, or keep them in memory. |
| Hardcoded secrets | Security | 0% | The component's source holds no secrets, keys or tokens. | Remove hardcoded secrets, API keys and tokens from source. Read them from environment configuration or a secrets manager instead. |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'data', 'isOpen', 'isClosed', 'clickHandler', 'oldProp', 'rawHtml', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Shadow tokens | Design Token Compliance | 0% | Every shadow value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded shadow values with elevation tokens so depth reads coherently across the system. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: data, isOpen, isClosed, clickHandler, oldProp, rawHtml. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Valid roles | Accessibility | 0% | Every role the component declares is one the platform defines. | Replace each role the platform does not define with one it does, or use the element that already has that role. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Keyboard operability | Accessibility | 50% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Deferred work | Code Quality | 60% | The component's source records little deferred work in comments. | Resolve or file issues for the 2 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

5 elements, nested 2 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div      role="buton"  ·  8 styles, 8 hardcoded
├─ span
├─ span  text from prop
├─ span  text from prop
└─ a     name "more"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **div** — Responds to pointer input but not to the keyboard.
- (~) **div** — Rhodist could not tell what kind of element \<div> is.
- (~) **div** — 8 hardcoded style values that could come from design tokens.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (i) **a** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Widget
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Widget: [0.93, 0.50] radius: 8, color: #1a7f37
    DropShadowItemView: [0.82, 0.86]
    LinkButton · repo/ssr-testing +1 tied: [0.58, 0.66]
    PickerButton: [0.56, 0.85]
    PanelPresets: [0.51, 0.74]
    Page · repo/ssr-testing: [0.30, 0.71]
    DocsPager: [0.29, 0.77]
    ProgressTrackerIndicatorUIControl: [0.12, 0.81]
    NzAnchorLink: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [DropShadowItemView](../leboncoin-spark-ios/sparkdemo-dropshadowitemview.md) |
| 0.37 | 2 | [LinkButton · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-linkbutton.md), [LinkButton · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-linkbutton.md) |
| 0.37 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.37 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.38 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.38 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.39 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.39 | 1 | [NzAnchorLink](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) |
| 0.39 | 1 | [GithubButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-githubbutton.md) |
| 0.39 | 1 | [FooterItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footeritem.md) |
| 0.39 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.39 | 2 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md), [NormalOkBtn](../ant-design-ant-design/antd-normalokbtn.md) |
| 0.39 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.39 | 1 | [Item](../leboncoin-spark-android/spark-core-item.md) |
| 0.40 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.40 | 1 | [IconButtonNestedSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-iconbuttonnestedslottable.md) |
| 0.40 | 1 | [PriceTag](../acme-storefront/acme-storefront-pricetag.md) |
| 0.40 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.40 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.41 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |
| 0.41 | 1 | [SidebarSponsorMobile](../huntabyte-bits-ui/docs-sidebarsponsormobile.md) |
| 0.41 | 1 | [ToastView](../leboncoin-spark-ios/sparkdemo-toastview.md) |
| 0.41 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.41 | 1 | [ComponentMeta](../ng-zorro-ng-zorro-antd/ng-zorro-antd-componentmeta.md) |
| 0.41 | 2 | [OneSlidePerMove](../leboncoin-spark-web/spark-oneslidepermove.md), [TwoSlidesPerPage](../leboncoin-spark-web/spark-twoslidesperpage.md) |
| 0.41 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.41 | 1 | [ProgressTrackerIndicatorView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.41 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.41 | 1 | [PanelPicker](../ant-design-ant-design/antd-panelpicker.md) |
| 0.41 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.41 | 1 | [MobileLink](../huntabyte-bits-ui/docs-mobilelink.md) |
| 0.41 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.41 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toolbar-page-page.md) |
| 0.41 | 1 | [Menu.LinkItem](../leboncoin-spark-web/spark-ui-components-menu-linkitem.md) |
| 0.41 | 2 | [MeterDemoCustom](../huntabyte-bits-ui/docs-meterdemocustom.md), [ProgressDemoCustom](../huntabyte-bits-ui/docs-progressdemocustom.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scoring-button-bad/src/widget.jsx`
- Read on 2026-12-04
- Fingerprint `6b2244849f80`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
