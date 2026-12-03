---
component: rhodist-pilot/primitives#apps/ssr-testing/app/accordion/page.tsx:Page
name: Page
repository: rhodist-pilot/primitives
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 58.33
dimensions:
  accessibility: 1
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
  - rhodist-pilot/primitives#apps/ssr-testing/app/dropdown-menu/page.tsx:Page
  - rhodist-pilot/primitives#apps/ssr-testing/app/context-menu/page.tsx:Page
  - leboncoin/spark-web#e2e/components/carousel/index.tsx:OneSlidePerMove
  - leboncoin/spark-web#e2e/components/carousel/index.tsx:TwoSlidesPerPage
  - rhodist-pilot/primitives#apps/ssr-testing/app/radio-group/page.tsx:Page
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 972e2b5c4a34
---

# Page

[← all components](../../README.md) · 58.3 · react · rhodist-pilot/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Page
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Page"]{1.000, 1.000, 0.500, 0.000, 0.000, 0.857, 1.000, 0.500, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 86% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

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
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 9 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

18 elements, nested 4 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Accordion.Root
├─ Accordion.Item
│  ├─ Accordion.Header
│  │  └─ Accordion.Trigger  name "One"
│  └─ Accordion.Content     name "Per erat orci nostra luctus sociosqu mus risus…"
├─ Accordion.Item
│  ├─ Accordion.Header
│  │  └─ Accordion.Trigger  name "Two"
│  └─ Accordion.Content     name "Cursus sed mattis commodo fermentum conubia ips…"
├─ Accordion.Item
│  ├─ Accordion.Header
│  │  └─ Accordion.Trigger  name "Three (disabled)"
│  └─ Accordion.Content     name "Sociis hac sapien turpis conubia sagittis justo…"
└─ Accordion.Item
   ├─ Accordion.Header
   │  └─ Accordion.Trigger  name "Four"
   └─ Accordion.Content     name "Odio placerat quisque sapien sagittis non socii…"
      └─ button             name "Cool"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Accordion.Trigger** — Text written directly into the component, not through translation.
- (i) **Accordion.Content** — Text written directly into the component, not through translation.
- (i) **Accordion.Trigger** — Text written directly into the component, not through translation.
- (i) **Accordion.Content** — Text written directly into the component, not through translation.
- (i) **Accordion.Trigger** — Text written directly into the component, not through translation.
- (i) **Accordion.Content** — Text written directly into the component, not through translation.
- (i) **Accordion.Trigger** — Text written directly into the component, not through translation.
- (i) **Accordion.Content** — Text written directly into the component, not through translation.
- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Accordion.Content | `radix-ui` | _not audited_ |
| Accordion.Header | `radix-ui` | _not audited_ |
| [Accordion.Item](../leboncoin-spark-web/spark-ui-components-accordion-item.md) | `radix-ui` | 79.5 |
| Accordion.Root | `radix-ui` | _not audited_ |
| Accordion.Trigger | `radix-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Page · repo/ssr-testing: [0.93, 0.50] radius: 8, color: #1a7f37
    Page · repo/ssr-testing: [0.82, 0.27]
    Page · repo/ssr-testing: [0.80, 0.27]
    OneSlidePerMove +1 tied: [0.41, 0.90]
    Page · repo/ssr-testing: [0.26, 0.27]
    Page · repo/ssr-testing: [0.19, 0.27]
    Page · repo/ssr-testing: [0.19, 0.27]
    Page · repo/ssr-testing: [0.11, 0.27]
    Page · repo/ssr-testing: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-dropdown-menu-page-page.md) |
| 0.16 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-context-menu-page-page.md) |
| 0.19 | 2 | [OneSlidePerMove](../leboncoin-spark-web/spark-oneslidepermove.md), [TwoSlidesPerPage](../leboncoin-spark-web/spark-twoslidesperpage.md) |
| 0.20 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-radio-group-page-page.md) |
| 0.20 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-alert-dialog-page-page.md) |
| 0.20 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-menubar-page-page.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-dialog-page-page.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-tabs-page-page.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-navigation-menu-page-page.md) |
| 0.22 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-toast-page-page.md) |
| 0.23 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-form-page-page.md) |
| 0.23 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-popover-page-page.md) |
| 0.23 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-tooltip-page-page.md) |
| 0.24 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-hover-card-page-page.md) |
| 0.24 | 1 | [DialogShadowRootTest](../sveltejs-kit/tests-dialogshadowroottest.md) |
| 0.24 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-toolbar-page-page.md) |
| 0.24 | 2 | [DialogForm](../leboncoin-spark-web/spark-dialogform.md), [DrawerForm](../leboncoin-spark-web/spark-drawerform.md) |
| 0.24 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.24 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.24 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.25 | 2 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-collapsible-page-page.md), [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-toggle-group-page-page.md) |
| 0.25 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.26 | 1 | [TooltipTriggerTeardownTest](../sveltejs-kit/tests-tooltiptriggerteardowntest.md) |
| 0.26 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.26 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-checkbox-page-page.md) |
| 0.26 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.26 | 1 | [A11yMenu](../leboncoin-spark-web/spark-a11ymenu.md) |
| 0.26 | 1 | [A11yRadioGroup](../leboncoin-spark-web/spark-a11yradiogroup.md) |
| 0.27 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-avatar-page-page.md) |
| 0.27 | 2 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-progress-page-page.md), [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-switch-page-page.md) |
| 0.27 | 1 | [Toast](../leboncoin-spark-web/spark-ui-components-toast.md) |
| 0.27 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.27 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.28 | 1 | [TooltipTriggerDetachTest](../sveltejs-kit/tests-tooltiptriggerdetachtest.md) |
| 0.28 | 1 | [AlertDialogDemo](../huntabyte-bits-ui/docs-alertdialogdemo.md) |
| 0.28 | 1 | [RadioGroupDemo](../huntabyte-bits-ui/docs-radiogroupdemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `apps/ssr-testing/app/accordion/page.tsx`
- Read on 2026-12-02
- Fingerprint `972e2b5c4a34`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
