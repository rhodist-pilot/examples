---
component: rhodist-pilot/primitives#apps/ssr-testing/app/slot/page.tsx:Page
name: Page
repository: rhodist-pilot/primitives
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 53.05
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 0.5
  documentation: 0
  i18n: 0
  performance: 0.8571
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - no-known-vulnerabilities
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/tabs-demo.svelte:TabsDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/separator-demo.svelte:SeparatorDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/collapsible-hidden-until-found-demo.svelte:CollapsibleHiddenUntilFoundDemo
  - rhodist-pilot/primitives#apps/ssr-testing/app/rsc/page.tsx:Page
  - huntabyte/bits-ui#docs/src/lib/components/demos/avatar-demo-link-preview.svelte:AvatarDemoLinkPreview
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 0408484c6467
---

# Page

[← all components](../../README.md) · 53.0 · react · rhodist-pilot/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Page
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Page"]{1.000, 0.500, 0.000, 0.000, 0.857, 1.000, 0.500, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 86% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 45 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

67 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ p                                 name "All components should be rendered as links"
├─ h2                                name "Client.LinkButton"
├─ Client.LinkButton                 name "children"
├─ h2                                name "Client.Button as Client.Link"
├─ Client.Button
│  └─ Client.Link                    name "children"
├─ h2                                name "Client.Button as Server.Link"
├─ Client.Button
│  └─ Server.Link                    name "children"
├─ h2                                name "Client.Button as Client.LinkSlottable"
├─ Client.Button
│  └─ Client.LinkSlottable           name "children"
├─ h2                                name "Client.Button as Server.LinkSlottable"
├─ Client.Button
│  └─ Server.LinkSlottable           name "children"
├─ h2                                name "Client.ButtonSlottable as Server.Link"
├─ Client.ButtonSlottable
│  └─ Server.Link                    name "children"
├─ h2                                name "Client.ButtonSlottable as Client.Link"
├─ Client.ButtonSlottable
│  └─ Client.Link                    name "children"
├─ h2                                name "Client.ButtonNestedSlottable as Server.Link"
├─ Client.ButtonNestedSlottable
│  └─ Server.Link                    name "children"
├─ h2                                name "Client.ButtonNestedSlottable as Client.Link"
├─ Client.ButtonNestedSlottable
│  └─ Client.Link                    name "children"
├─ h2                                name "Client.IconButtonNestedSlottable as Server.Link"
├─ Client.IconButtonNestedSlottable
│  └─ Server.Link                    name "children"
├─ h2                                name "Client.IconButtonNestedSlottable as Client.Link"
├─ Client.IconButtonNestedSlottable
│  └─ Client.Link                    name "children"
├─ hr
├─ h2                                name "Server.LinkButton"
├─ Server.LinkButton                 name "children"
├─ h2                                name "Server.Button as Server.Link"
├─ Server.Button
│  └─ Server.Link                    name "children"
├─ h2                                name "Server.Button as Client.Link"
├─ Server.Button
│  └─ Client.Link                    name "children"
├─ h2                                name "Server.Button as Server.LinkSlottable"
├─ Server.Button
│  └─ Server.LinkSlottable           name "children"
├─ h2                                name "Server.Button as Client.LinkSlottable"
├─ Server.Button
│  └─ Client.LinkSlottable           name "children"
├─ h2                                name "Server.ButtonSlottable as Client.Link"
├─ Server.ButtonSlottable
│  └─ Client.Link                    name "children"
├─ h2                                name "Server.ButtonSlottable as Server.Link"
├─ Server.ButtonSlottable
│  └─ Server.Link                    name "children"
├─ h2                                name "Server.ButtonNestedSlottable as Client.Link"
├─ Server.ButtonNestedSlottable
│  └─ Client.Link                    name "children"
├─ h2                                name "Server.ButtonNestedSlottable as Server.Link"
├─ Server.ButtonNestedSlottable
│  └─ Server.Link                    name "children"
├─ h2                                name "Server.IconButtonNestedSlottable as Server.Link"
├─ Server.IconButtonNestedSlottable
│  └─ Server.Link                    name "children"
├─ h2                                name "Server.IconButtonNestedSlottable as Client.Link"
└─ Server.IconButtonNestedSlottable
   └─ Client.Link                    name "children"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **p** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Client.LinkButton** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Client.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Server.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Client.LinkSlottable** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Server.LinkSlottable** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Server.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Client.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Server.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Client.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Server.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Client.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Server.LinkButton** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Server.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Client.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Server.LinkSlottable** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Client.LinkSlottable** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Client.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Server.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Client.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Server.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Server.Link** — Text written directly into the component, not through translation.
- (i) **h2** — Text written directly into the component, not through translation.
- (i) **Client.Link** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Client.Button | `./client` | _not audited_ |
| Client.ButtonNestedSlottable | `./client` | _not audited_ |
| Client.ButtonSlottable | `./client` | _not audited_ |
| Client.IconButtonNestedSlottable | `./client` | _not audited_ |
| Client.Link | `./client` | _not audited_ |
| Client.LinkButton | `./client` | _not audited_ |
| Client.LinkSlottable | `./client` | _not audited_ |
| Server.Button | `./server` | _not audited_ |
| Server.ButtonNestedSlottable | `./server` | _not audited_ |
| Server.ButtonSlottable | `./server` | _not audited_ |
| Server.IconButtonNestedSlottable | `./server` | _not audited_ |
| Server.Link | `./server` | _not audited_ |
| Server.LinkButton | `./server` | _not audited_ |
| Server.LinkSlottable | `./server` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Page · repo/ssr-testing: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsDemo: [0.82, 0.63]
    SeparatorDemo: [0.46, 0.66]
    CollapsibleHiddenUntilFoundDemo: [0.39, 0.63]
    Page · repo/ssr-testing: [0.33, 0.54]
    AvatarDemoLinkPreview +1 tied: [0.18, 0.63]
    Home · playground-react: [0.09, 0.25]
    Index: [0.08, 0.23]
    Page · repo/ssr-testing: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [TabsDemo](../huntabyte-bits-ui/docs-tabsdemo.md) |
| 0.18 | 1 | [SeparatorDemo](../huntabyte-bits-ui/docs-separatordemo.md) |
| 0.19 | 1 | [CollapsibleHiddenUntilFoundDemo](../huntabyte-bits-ui/docs-collapsiblehiddenuntilfounddemo.md) |
| 0.20 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.22 | 2 | [AvatarDemoLinkPreview](../huntabyte-bits-ui/docs-avatardemolinkpreview.md), [LinkPreviewDemo](../huntabyte-bits-ui/docs-linkpreviewdemo.md) |
| 0.23 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.23 | 1 | [Index](../tailwindlabs-headlessui/playground-react-index.md) |
| 0.23 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-portal-page-page.md) |
| 0.24 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-one-time-password-field-page-page.md) |
| 0.24 | 2 | [Error · next](../vercel-next-js/next-error.md), [Error · next](../vercel-next-js/next-error.md) |
| 0.24 | 2 | [RatingGroupDemoNoHover](../huntabyte-bits-ui/docs-ratinggroupdemonohover.md), [RatingGroupDemoRtl](../huntabyte-bits-ui/docs-ratinggroupdemortl.md) |
| 0.25 | 1 | [BitsConfigTest](../sveltejs-kit/tests-bitsconfigtest.md) |
| 0.25 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.26 | 1 | [CustomPortalContainer](repo-ssr-testing-customportalcontainer.md) |
| 0.26 | 1 | [FiveSegmentTypesExample](../leboncoin-spark-android/spark-catalog-fivesegmenttypesexample.md) |
| 0.26 | 1 | [TooltipDemoTether](../huntabyte-bits-ui/docs-tooltipdemotether.md) |
| 0.26 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) |
| 0.26 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) |
| 0.26 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-select-page-page.md) |
| 0.26 | 1 | [ExampleMenu](../tailwindlabs-headlessui/playground-react-examplemenu.md) |
| 0.26 | 1 | [DialogFocusIssue](../tailwindlabs-headlessui/playground-react-dialogfocusissue.md) |
| 0.26 | 1 | [CardSound](../huntabyte-bits-ui/docs-cardsound.md) |
| 0.26 | 1 | [PopoverDemoHover](../huntabyte-bits-ui/docs-popoverdemohover.md) |
| 0.26 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.26 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-react-page-examples-combobox-combobox-virtualized-cded9e83-home.md) |
| 0.26 | 1 | [SizesExample](../leboncoin-spark-android/spark-catalog-sizesexample.md) |
| 0.26 | 1 | [MeterDemo](../huntabyte-bits-ui/docs-meterdemo.md) |
| 0.27 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.27 | 2 | [CustomColorsExample](../leboncoin-spark-android/spark-catalog-customcolorsexample.md), [ThreeSegmentTypesExample](../leboncoin-spark-android/spark-catalog-threesegmenttypesexample.md) |
| 0.27 | 1 | [DataAttrsValueContentMobile](../huntabyte-bits-ui/docs-dataattrsvaluecontentmobile.md) |
| 0.27 | 1 | [ProgressDemo](../huntabyte-bits-ui/docs-progressdemo.md) |
| 0.27 | 1 | [ConditionalPortal](repo-ssr-testing-conditionalportal.md) |
| 0.28 | 1 | [ContentTypesExample](../leboncoin-spark-android/spark-catalog-contenttypesexample.md) |
| 0.28 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.28 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.28 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `apps/ssr-testing/app/slot/page.tsx`
- Read on 2026-12-02
- Fingerprint `0408484c6467`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
