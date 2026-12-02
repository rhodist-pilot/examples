---
component: NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/header/header.component.ts:Header
name: Header
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 0.0.0-NOT-USED
score: 58.54
dimensions:
  accessibility: 0.9048
  api-design: 1
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0.1
  i18n: 0.3704
  performance: 0.9731
  resilience: null
  security: 1
  testing: 0
  token-compliance: 0.2134
  versioning: null
findings: 19
failing:
  - border-tokens
  - button-name
  - color-tokens
  - component-description
  - composed-content
  - edge-case-coverage
  - few-hardcoded-values
  - import-hygiene
  - shadow-tokens
  - spacing-tokens
  - ssr-compatibility
  - state-coverage
  - test-existence
  - text-overflow-handling
  - theme-compatibility
  - translatable-text
  - typography-tokens
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#e2e/a11y/pages/Card.tsx:A11yCard
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/header/navigation.component.ts:Navigation
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/component-meta/component-meta.component.ts:ComponentMeta
  - leboncoin/spark-web#e2e/a11y/pages/Drawer.tsx:A11yDrawer
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/components-overview/components-overview.component.ts:ComponentsOverview
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 301294e167ca
---

# Header

[← all components](../../README.md) · 58.5 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Header
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Header"]{0.905, 0.213, 1.000, 0.100, 0.000, 0.973, 0.938, 1.000, 0.370, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 90% |
| Design Token Compliance | 0.12 | 60% | 1 of 8 | 21%, below threshold |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 3 · 2 could not be checked | 97% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 3 | 37%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Hardcoded values | Design Token Compliance | 0% | The component's styles carry few values that a token change cannot reach. | Reduce the total hardcoded style values (45 found). Each one is a value that cannot respond to a token change. |
| Shadow tokens | Design Token Compliance | 0% | Every shadow value that a design token could carry comes from one. | Replace hardcoded shadow values with elevation tokens so depth reads coherently across the system. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 3 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Border tokens | Design Token Compliance | 13% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Text overflow | Internationalization | 17% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Typography tokens | Design Token Compliance | 31% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Color tokens | Design Token Compliance | 47% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Button names | Accessibility | 50% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 10 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

19 elements, nested 5 deep: 3 interactive, 6 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
header
├─ nz-icon          when app.isMobile is true
└─ div
   ├─ div
   │  └─ a
   │     ├─ img     name "logo"
   │     └─ strong  name "NG-ZORRO"
   └─ div
      └─ div
ul                  when searching is false or app.responsive is false
nz-select           when app.responsive is not 'crowded'
button              when app.responsive is not 'crowded'
├─ span             name "中"
└─ span             name "En"
button              when app.responsive is not 'crowded'
└─ nz-icon
   └─ :svg:svg
      └─ :svg:path
app-github-btn      when app.responsive is not 'crowded'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (i) **strong** — Text written directly into the component, not through translation.
- (~) **nz-select** — Rhodist could not tell what kind of element \<nz-select> is.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (!) **button** — Interactive, with no accessible name.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **:svg:svg** — Rhodist could not tell what kind of element <:svg:svg> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **app-github-btn** — Rhodist could not tell what kind of element \<app-github-btn> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Header
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Header: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yCard: [0.82, 0.53]
    Navigation: [0.60, 0.90]
    ComponentMeta: [0.40, 0.37]
    A11yDrawer: [0.23, 0.40]
    ComponentsOverview: [0.17, 0.33]
    A11yVisuallyHidden: [0.16, 0.50]
    A11yPopover: [0.13, 0.40]
    PromoBanner: [0.08, 0.48]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [A11yCard](../leboncoin-spark-web/spark-a11ycard.md) |
| 0.36 | 1 | [Navigation](ng-zorro-antd-navigation.md) |
| 0.37 | 1 | [ComponentMeta](ng-zorro-antd-componentmeta.md) |
| 0.38 | 1 | [A11yDrawer](../leboncoin-spark-web/spark-a11ydrawer.md) |
| 0.38 | 1 | [ComponentsOverview](ng-zorro-antd-componentsoverview.md) |
| 0.38 | 1 | [A11yVisuallyHidden](../leboncoin-spark-web/spark-a11yvisuallyhidden.md) |
| 0.38 | 1 | [A11yPopover](../leboncoin-spark-web/spark-a11ypopover.md) |
| 0.39 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.39 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.39 | 1 | [EdgeToEdgeExample](../leboncoin-spark-android/spark-catalog-edgetoedgeexample.md) |
| 0.40 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.40 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.41 | 1 | [A11yButton](../leboncoin-spark-web/spark-a11ybutton.md) |
| 0.41 | 1 | [OtherView](../leboncoin-spark-ios/sparkdemo-otherview.md) |
| 0.41 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.42 | 1 | [A11yFileUpload](../leboncoin-spark-web/spark-a11yfileupload.md) |
| 0.42 | 1 | [A11yAlertDialog](../leboncoin-spark-web/spark-a11yalertdialog.md) |
| 0.42 | 1 | [A11yProgress](../leboncoin-spark-web/spark-a11yprogress.md) |
| 0.42 | 1 | [A11yInput](../leboncoin-spark-web/spark-a11yinput.md) |
| 0.42 | 1 | [A11yCollapsible](../leboncoin-spark-web/spark-a11ycollapsible.md) |
| 0.42 | 1 | [App · ng-zorro-antd](ng-zorro-antd-app.md) |
| 0.42 | 1 | [A11yTextarea](../leboncoin-spark-web/spark-a11ytextarea.md) |
| 0.42 | 1 | [A11yBadge](../leboncoin-spark-web/spark-a11ybadge.md) |
| 0.42 | 1 | [SiteHeader](../huntabyte-bits-ui/docs-siteheader.md) |
| 0.43 | 1 | [Footer](ng-zorro-antd-footer.md) |
| 0.43 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.43 | 1 | [A11yDialog](../leboncoin-spark-web/spark-a11ydialog.md) |
| 0.43 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.43 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.43 | 1 | [A11ySelect](../leboncoin-spark-web/spark-a11yselect.md) |
| 0.43 | 1 | [TooltipTriggerDetachTest](../sveltejs-kit/tests-tooltiptriggerdetachtest.md) |
| 0.43 | 1 | [ComponentConfigurationView](../leboncoin-spark-ios/sparkdemo-componentconfigurationview.md) |
| 0.43 | 1 | [TabsInDialog](../tailwindlabs-headlessui/playground-vue-tabsindialog.md) |
| 0.43 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.43 | 1 | [Callout](../acme-design-system/fixture-feature-vue-scss-callout.md) |
| 0.43 | 1 | [A11yTabs](../leboncoin-spark-web/spark-a11ytabs.md) |
| 0.43 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.43 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.43 | 1 | [A11yTextLink](../leboncoin-spark-web/spark-a11ytextlink.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scripts/site/doc/app/header/header.component.ts`
- Read on 2026-12-02
- Fingerprint `301294e167ca`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
