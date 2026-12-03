---
component: rhodist-pilot/primitives#apps/ssr-testing/app/layout.tsx:Layout
name: Layout
repository: rhodist-pilot/primitives
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 34.58
dimensions:
  accessibility: null
  api-design: 0.4
  code-quality: 0.9167
  composition: 0.625
  dependencies: 0.5
  documentation: 0
  i18n: 0.0526
  performance: 0.8571
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 0.24
  versioning: null
findings: 17
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - import-hygiene
  - input-documentation
  - no-known-vulnerabilities
  - required-input-defaults
  - spacing-tokens
  - state-coverage
  - style-overrides
  - test-existence
  - theme-compatibility
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#playgrounds/react/app/layout.tsx:RootLayout
  - huntabyte/bits-ui#docs/src/lib/components/demos/context-menu-demo.svelte:ContextMenuDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/dropdown-menu-demo.svelte:DropdownMenuDemo
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeterTrack.tsx:CircularMeter.Track
  - huntabyte/bits-ui#docs/src/lib/components/demos/avatar-demo-link-preview.svelte:AvatarDemoLinkPreview
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 4df530e26631
---

# Layout

[← all components](../../README.md) · 34.6 · react · rhodist-pilot/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Layout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Layout"]{0.240, 0.400, 0.000, 0.000, 0.857, 0.917, 0.500, 0.053, 0.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 24%, below threshold |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 86% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 5%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Translatable text | Internationalization | 5% | Every piece of text the component shows can be translated. | Wrap the 36 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 39% | The component delivers 155.1 KB of code from outside its repository, most of it from next, path-to-regexp, @swc/helpers. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

43 elements, nested 6 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
React.StrictMode
└─ html
   └─ body               2 styles, 2 hardcoded
      ├─ h1              name "SSR / RSC testing"
      └─ div             2 styles, 2 hardcoded
         ├─ div          3 styles, 3 hardcoded
         │  ├─ Link      name "AccessibleIcon"
         │  ├─ Link      name "Accordion"
         │  ├─ Link      name "AlertDialog"
         │  ├─ Link      name "Avatar"
         │  ├─ Link      name "Checkbox"
         │  ├─ Link      name "Collapsible"
         │  ├─ Link      name "ContextMenu"
         │  ├─ Link      name "Dialog"
         │  ├─ Link      name "DropdownMenu"
         │  ├─ Link      name "Form"
         │  ├─ Link      name "HoverCard"
         │  ├─ Link      name "Label"
         │  ├─ Link      name "Menubar"
         │  ├─ Link      name "NavigationMenu"
         │  ├─ Link      name "OneTimePasswordField"
         │  ├─ Link      name "PasswordToggleField"
         │  ├─ Link      name "Popover"
         │  ├─ Link      name "Portal"
         │  ├─ Link      name "Progress"
         │  ├─ Link      name "Primitive merge (RSC boundary)"
         │  ├─ Link      name "RadioGroup"
         │  ├─ Link      name "RSC (server import guard)"
         │  ├─ Link      name "RovingFocusGroup"
         │  ├─ Link      name "ScrollArea"
         │  ├─ Link      name "Select"
         │  ├─ Link      name "Separator"
         │  ├─ Link      name "Slider"
         │  ├─ Link      name "Slot"
         │  ├─ Link      name "Switch"
         │  ├─ Link      name "Tabs"
         │  ├─ Link      name "Toast"
         │  ├─ Link      name "ToggleGroup"
         │  ├─ Link      name "Toolbar"
         │  ├─ Link      name "Tooltip"
         │  └─ Link      name "VisuallyHidden"
         └─ div          text from prop
            └─ children  text from prop  ·  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **html** — Rhodist could not tell what kind of element \<html> is.
- (~) **body** — Rhodist could not tell what kind of element \<body> is.
- (~) **body** — 2 hardcoded style values that could come from design tokens.
- (i) **h1** — Text written directly into the component, not through translation.
- (~) **div** — 2 hardcoded style values that could come from design tokens.
- (~) **div** — 3 hardcoded style values that could come from design tokens.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.
- (i) **Link** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Link | `next/link` | _not audited_ |
| React.StrictMode | `react` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Layout
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Layout: [0.93, 0.50] radius: 8, color: #1a7f37
    RootLayout: [0.82, 0.66]
    ContextMenuDemo: [0.53, 0.76]
    DropdownMenuDemo: [0.53, 0.76]
    CircularMeter.Track: [0.30, 0.90]
    AvatarDemoLinkPreview +1 tied: [0.23, 0.76]
    CollapsibleDemo: [0.13, 0.76]
    AccordionDemoCheckoutSteps: [0.09, 0.77]
    Page · repo/ssr-testing: [0.08, 0.71]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [RootLayout](../tailwindlabs-headlessui/playground-react-rootlayout.md) |
| 0.28 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.28 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.29 | 1 | [CircularMeter.Track](../leboncoin-spark-web/spark-ui-components-circularmeter-track.md) |
| 0.29 | 2 | [AvatarDemoLinkPreview](../huntabyte-bits-ui/docs-avatardemolinkpreview.md), [LinkPreviewDemo](../huntabyte-bits-ui/docs-linkpreviewdemo.md) |
| 0.30 | 1 | [CollapsibleDemo](../huntabyte-bits-ui/docs-collapsibledemo.md) |
| 0.30 | 1 | [AccordionDemoCheckoutSteps](../huntabyte-bits-ui/docs-accordiondemocheckoutsteps.md) |
| 0.30 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-radio-group-page-page.md) |
| 0.30 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-menubar-page-page.md) |
| 0.30 | 2 | [Error · next](../vercel-next-js/next-error.md), [Error · next](../vercel-next-js/next-error.md) |
| 0.31 | 2 | [ButtonSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonslottable.md), [ButtonSlottable · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonslottable.md) |
| 0.31 | 2 | [DialogForm](../leboncoin-spark-web/spark-dialogform.md), [DrawerForm](../leboncoin-spark-web/spark-drawerform.md) |
| 0.31 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-alert-dialog-page-page.md) |
| 0.31 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-scroll-area-page-page.md) |
| 0.31 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-navigation-menu-page-page.md) |
| 0.31 | 1 | [IconButtonNestedSlottable](repo-ssr-testing-apps-ssr-testing-app-slot-server-iconbuttonnestedslottable.md) |
| 0.31 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-dialog-page-page.md) |
| 0.32 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.32 | 1 | [TooltipDemoTether](../huntabyte-bits-ui/docs-tooltipdemotether.md) |
| 0.32 | 1 | [Index](../tailwindlabs-headlessui/playground-react-index.md) |
| 0.32 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-tabs-page-page.md) |
| 0.32 | 1 | [MainTreeProvider](../tailwindlabs-headlessui/headlessui-react-maintreeprovider.md) |
| 0.32 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.32 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-portal-page-page.md) |
| 0.32 | 8 | [Combobox.LeadingIcon](../leboncoin-spark-web/spark-ui-components-combobox-leadingicon.md), [ComboboxGroupProvider](../leboncoin-spark-web/spark-ui-components-comboboxgroupprovider.md), [Dropdown.LeadingIcon](../leboncoin-spark-web/spark-ui-components-dropdown-leadingicon.md), [DropdownGroupProvider](../leboncoin-spark-web/spark-ui-components-dropdowngroupprovider.md), [Select.LeadingIcon](../leboncoin-spark-web/spark-ui-components-select-leadingicon.md), [SelectGroupProvider](../leboncoin-spark-web/spark-ui-components-selectgroupprovider.md) and 2 more |
| 0.32 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](../leboncoin-spark-web/spark-ui-components-popoverprovider.md), [PrimitiveNode](repo-ssr-testing-primitivenode.md) |
| 0.32 | 1 | [MobileNav](../huntabyte-bits-ui/docs-mobilenav.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `apps/ssr-testing/app/layout.tsx`
- Read on 2026-12-02
- Fingerprint `4df530e26631`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
