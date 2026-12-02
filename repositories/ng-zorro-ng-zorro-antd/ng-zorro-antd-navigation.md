---
component: NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/header/navigation.component.ts:Navigation
name: Navigation
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 0.0.0-NOT-USED
score: 72.7
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0.1
  i18n: 0.4286
  performance: 0.9845
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 9
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - state-coverage
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/side/side.component.ts:Side
  - huntabyte/bits-ui#docs/src/lib/components/docs-pager.svelte:DocsPager
  - ant-design/antd-token-previewer#es/ThemeEditor.js:ThemeEditor
  - tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/appear.tsx:AppearExample
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-controlled-trigger-id.svelte:TooltipDemoControlledTriggerId
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6eb2ebe1754e
---

# Navigation

[← all components](../../README.md) · 72.7 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Navigation
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Navigation"]{1.000, 1.000, 1.000, 0.100, 0.000, 0.985, 0.938, 1.000, 0.429, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 3 · 2 could not be checked | 98% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 43%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

17 elements, nested 4 deep: 2 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ul
├─ li
│  └─ a
│     └─ span  text from computed
├─ li
│  └─ a
│     └─ span  text from computed
├─ li
│  └─ a
│     └─ span  text from computed
├─ li          when app.isMobile is false and app.responsive is 'crowded'
│  ├─ nz-icon  conditionally
│  └─ ul
├─ li          conditionally
│  └─ a        name "Github"
└─ li          conditionally
   └─ a        text from computed
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (i) **a** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Navigation
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Navigation: [0.93, 0.50] radius: 8, color: #1a7f37
    Side: [0.82, 0.37]
    DocsPager: [0.60, 0.26]
    ThemeEditor: [0.56, 0.27]
    AppearExample: [0.26, 0.10]
    TooltipDemoControlledTriggerId: [0.20, 0.30]
    MenuWithTransitionAndPopper: [0.16, 0.39]
    SlideOver: [0.14, 0.40]
    ComboboxVirtualized: [0.08, 0.23]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [Side](ng-zorro-antd-side.md) |
| 0.32 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.32 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.34 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.34 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.35 | 1 | [MenuWithTransitionAndPopper](../tailwindlabs-headlessui/playground-vue-menuwithtransitionandpopper.md) |
| 0.35 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.35 | 1 | [ComboboxVirtualized](../tailwindlabs-headlessui/playground-vue-comboboxvirtualized.md) |
| 0.35 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.36 | 1 | [Menu.LinkItem](../leboncoin-spark-web/spark-ui-components-menu-linkitem.md) |
| 0.36 | 1 | [A11yDrawer](../leboncoin-spark-web/spark-a11ydrawer.md) |
| 0.36 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) |
| 0.36 | 1 | [FooterItem](ng-zorro-antd-footeritem.md) |
| 0.36 | 1 | [Header](ng-zorro-antd-header.md) |
| 0.36 | 1 | [DialogDemo](../huntabyte-bits-ui/docs-dialogdemo.md) |
| 0.36 | 1 | [A11yPopover](../leboncoin-spark-web/spark-a11ypopover.md) |
| 0.36 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.37 | 1 | [DropdownWithAdjacentButtons](../leboncoin-spark-web/spark-dropdownwithadjacentbuttons.md) |
| 0.37 | 1 | [A11yCard](../leboncoin-spark-web/spark-a11ycard.md) |
| 0.37 | 1 | [TocTree](../huntabyte-bits-ui/docs-toctree.md) |
| 0.37 | 2 | [MenuWithFloatingUi](../tailwindlabs-headlessui/playground-vue-menuwithfloatingui.md), [MenuWithPopper](../tailwindlabs-headlessui/playground-vue-menuwithpopper.md) |
| 0.37 | 3 | [ComboboxCountries](../tailwindlabs-headlessui/playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](../tailwindlabs-headlessui/playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](../tailwindlabs-headlessui/playground-vue-comboboxwithpuretailwind.md) |
| 0.37 | 1 | [TooltipDemoTether](../huntabyte-bits-ui/docs-tooltipdemotether.md) |
| 0.37 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.37 | 1 | [PopoverDemoHover](../huntabyte-bits-ui/docs-popoverdemohover.md) |
| 0.37 | 1 | [RadioGroup](../tailwindlabs-headlessui/playground-vue-radiogroup.md) |
| 0.37 | 1 | [DataAttrsValueContentMobile](../huntabyte-bits-ui/docs-dataattrsvaluecontentmobile.md) |
| 0.37 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.37 | 1 | [VirtualExample](../tailwindlabs-headlessui/playground-vue-virtualexample.md) |
| 0.38 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.38 | 4 | [Pagination.FirstPageTrigger](../leboncoin-spark-web/spark-ui-components-pagination-firstpagetrigger.md), [Pagination.LastPageTrigger](../leboncoin-spark-web/spark-ui-components-pagination-lastpagetrigger.md), [Pagination.NextTrigger](../leboncoin-spark-web/spark-ui-components-pagination-nexttrigger.md), [Pagination.PrevTrigger](../leboncoin-spark-web/spark-ui-components-pagination-prevtrigger.md) |
| 0.38 | 1 | [GithubButton](ng-zorro-antd-githubbutton.md) |
| 0.38 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.38 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scripts/site/doc/app/header/navigation.component.ts`
- Read on 2026-12-02
- Fingerprint `6eb2ebe1754e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
