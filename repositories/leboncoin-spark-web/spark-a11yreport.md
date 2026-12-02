---
component: leboncoin/spark-web#documentation/helpers/A11yReport/index.tsx:A11yReport
name: A11yReport
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 46.63
dimensions:
  accessibility: null
  api-design: 0.25
  code-quality: 0.9474
  composition: 0.375
  dependencies: 0.2972
  documentation: 0.0714
  i18n: 0.4
  performance: 0.7143
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 19
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - license-compatibility
  - loading-state-handling
  - pluralization
  - required-input-defaults
  - state-coverage
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-skip-delay.svelte:TooltipDemoSkipDelay
  - huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-no-viewport-demo.svelte:NavigationMenuNoViewportDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-demo.svelte:NavigationMenuDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-demo-force-mount.svelte:NavigationMenuDemoForceMount
  - huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-no-hover-demo.svelte:NavigationMenuNoHoverDemo
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 4a7ef1c48a6e
---

# A11yReport

[← all components](../../README.md) · 46.6 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title A11yReport
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yReport"]{1.000, 0.250, 0.071, 0.000, 0.714, 0.947, 0.297, 0.400, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 3 | 25%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 2 could not be checked | 71% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 30%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 2 | 40%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 4 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: of. |
| License compatibility | Dependencies | 0% | Every dependency carries a license the organization allows. | Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'of', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: of. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 5 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Callout
├─ p                name "This component didn't pass all tests for"
│  ├─ strong        name "WCAG 2.0 levels A and AA"
│  └─ strong        name "WCAG 2.1 levels A and AA"
└─ ul               text from i18n
   └─ li            for each item
      ├─ span
      │  └─ strong  text from prop
      └─ span       text from prop
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **p** — Text written directly into the component, not through translation.
- (i) **strong** — Text written directly into the component, not through translation.
- (i) **strong** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Callout | `@docs/helpers/Callout` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title A11yReport
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    A11yReport: [0.93, 0.50] radius: 8, color: #1a7f37
    TooltipDemoSkipDelay: [0.82, 0.71]
    NavigationMenuNoViewportDemo: [0.80, 0.71]
    NavigationMenuDemo +2 tied: [0.74, 0.71]
    NavigationMenuSubmenuDemo: [0.41, 0.71]
    Page · repo/ssr-testing: [0.33, 0.86]
    NavigationMenuSubmenuViewportDemo: [0.29, 0.71]
    TextColorPreview: [0.24, 0.60]
    Search: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.30 | 1 | [NavigationMenuNoViewportDemo](../huntabyte-bits-ui/docs-navigationmenunoviewportdemo.md) |
| 0.30 | 3 | [NavigationMenuDemo](../huntabyte-bits-ui/docs-navigationmenudemo.md), [NavigationMenuDemoForceMount](../huntabyte-bits-ui/docs-navigationmenudemoforcemount.md), [NavigationMenuNoHoverDemo](../huntabyte-bits-ui/docs-navigationmenunohoverdemo.md) |
| 0.31 | 1 | [NavigationMenuSubmenuDemo](../huntabyte-bits-ui/docs-navigationmenusubmenudemo.md) |
| 0.31 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-primitive-merge-page-page.md) |
| 0.31 | 1 | [NavigationMenuSubmenuViewportDemo](../huntabyte-bits-ui/docs-navigationmenusubmenuviewportdemo.md) |
| 0.31 | 1 | [TextColorPreview](spark-textcolorpreview.md) |
| 0.32 | 1 | [Search](../huntabyte-bits-ui/docs-docs-src-lib-components-search-search.md) |
| 0.32 | 1 | [OutlineColorPreview](spark-outlinecolorpreview.md) |
| 0.32 | 1 | [BackgroundColorPreview](spark-backgroundcolorpreview.md) |
| 0.32 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) |
| 0.32 | 1 | [AccordionDemo](../huntabyte-bits-ui/docs-accordiondemo.md) |
| 0.32 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-menubar-page-page.md) |
| 0.33 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-radio-group-page-page.md) |
| 0.33 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-alert-dialog-page-page.md) |
| 0.33 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-dialog-page-page.md) |
| 0.33 | 1 | [TooltipDemoDelayDuration](../huntabyte-bits-ui/docs-tooltipdemodelayduration.md) |
| 0.33 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-navigation-menu-page-page.md) |
| 0.33 | 1 | [TooltipDemoTether](../huntabyte-bits-ui/docs-tooltipdemotether.md) |
| 0.33 | 1 | [Side](../ng-zorro-ng-zorro-antd/ng-zorro-antd-side.md) |
| 0.33 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-tabs-page-page.md) |
| 0.33 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toast-page-page.md) |
| 0.33 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.33 | 1 | [PopoverDemoHover](../huntabyte-bits-ui/docs-popoverdemohover.md) |
| 0.33 | 1 | [DataAttrsValueContentMobile](../huntabyte-bits-ui/docs-dataattrsvaluecontentmobile.md) |
| 0.33 | 1 | [AdaptativeStackIllustrationView](../leboncoin-spark-ios/sparkdemo-adaptativestackillustrationview.md) |
| 0.33 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.34 | 1 | [A11yTextLink](spark-a11ytextlink.md) |
| 0.34 | 2 | [ComboboxDemo](../huntabyte-bits-ui/docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](../huntabyte-bits-ui/docs-comboboxdemoautoscrolldelay.md) |
| 0.34 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-tooltip-page-page.md) |
| 0.34 | 1 | [PropsTable](../huntabyte-bits-ui/docs-propstable.md) |
| 0.34 | 1 | [ContextMenuDemoNested](../huntabyte-bits-ui/docs-contextmenudemonested.md) |
| 0.34 | 1 | [NzListItemActions](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemactions.md) |
| 0.34 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-form-page-page.md) |
| 0.34 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-popover-page-page.md) |
| 0.34 | 1 | [AccordionDemoTransitions](../huntabyte-bits-ui/docs-accordiondemotransitions.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `documentation/helpers/A11yReport/index.tsx`
- Read on 2026-12-02
- Fingerprint `4a7ef1c48a6e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
