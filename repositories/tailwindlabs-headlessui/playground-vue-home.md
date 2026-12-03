---
component: tailwindlabs/headlessui#playgrounds/vue/src/components/Home.vue:Home
name: Home
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 57.03
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 0.432
  documentation: 0
  i18n: 0.5334
  performance: 0
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - no-known-vulnerabilities
  - pluralization
  - small-dependency-tree
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/linear/linear-command.svelte:LinearCommand
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/fixed-widgets/fixed-widgets.component.ts:FixedWidgets
  - tailwindlabs/headlessui#playgrounds/vue/src/components/tabs/simple-tabs.vue:SimpleTabs
  - vercel/next.js#dist/esm/pages/_error.js:Error
  - vercel/next.js#dist/esm/pages/_error.js:Error
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 20976124f913
---

# Home

[← all components](../../README.md) · 57.0 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Home
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Home"]{1.000, 1.000, 0.000, 0.000, 0.000, 1.000, 0.432, 0.533, 0.500, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 1 | 0%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 1 could not be checked | 43%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 2 | 53% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 50% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 10 runtime dependencies against a threshold of 3. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency tree size | Dependencies | 59% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 79 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 40% | The component delivers 149.3 KB of code from outside its repository, most of it from vue-router. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 6 deep: 0 interactive, 3 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ div
   ├─ h2                    name "Examples"
   └─ Examples              slot: default
      └─ ul
         └─ li
            ├─ h3           text from prop  ·  when children has items
            ├─ component    when children has items
            └─ router-link  text from prop  ·  when children is empty
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **h2** — Text written directly into the component, not through translation.
- (~) **component** — Rhodist could not tell what kind of element \<component> is.
- (~) **router-link** — Rhodist could not tell what kind of element \<router-link> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Examples | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Home
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Home · playground-vue: [0.93, 0.50] radius: 8, color: #1a7f37
    LinearCommand: [0.82, 0.52]
    FixedWidgets: [0.81, 0.83]
    SimpleTabs: [0.59, 0.54]
    Error · next +1 tied: [0.44, 0.42]
    Disclosure: [0.43, 0.45]
    VercelCommand: [0.15, 0.52]
    CommandPalette: [0.13, 0.36]
    AdaptativeStackIllustrationView: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [LinearCommand](../huntabyte-bits-ui/docs-linearcommand.md) |
| 0.28 | 1 | [FixedWidgets](../ng-zorro-ng-zorro-antd/ng-zorro-antd-fixedwidgets.md) |
| 0.29 | 1 | [SimpleTabs](playground-vue-simpletabs.md) |
| 0.30 | 2 | [Error · next](../vercel-next-js/next-error.md), [Error · next](../vercel-next-js/next-error.md) |
| 0.30 | 1 | [Disclosure](playground-vue-disclosure.md) |
| 0.31 | 1 | [VercelCommand](../huntabyte-bits-ui/docs-vercelcommand.md) |
| 0.31 | 1 | [CommandPalette](playground-vue-commandpalette.md) |
| 0.31 | 1 | [AdaptativeStackIllustrationView](../leboncoin-spark-ios/sparkdemo-adaptativestackillustrationview.md) |
| 0.31 | 1 | [Listbox](playground-vue-listbox.md) |
| 0.32 | 1 | [CommandPaletteWithGroups](playground-vue-commandpalettewithgroups.md) |
| 0.32 | 1 | [MobileNav](../huntabyte-bits-ui/docs-mobilenav.md) |
| 0.32 | 2 | [RatingGroupDemoNoHover](../huntabyte-bits-ui/docs-ratinggroupdemonohover.md), [RatingGroupDemoRtl](../huntabyte-bits-ui/docs-ratinggroupdemortl.md) |
| 0.32 | 1 | [VirtualExample](playground-vue-virtualexample.md) |
| 0.32 | 3 | [ComboboxCountries](playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) |
| 0.32 | 1 | [Switch](playground-vue-switch.md) |
| 0.32 | 1 | [NzMessageContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) |
| 0.32 | 1 | [DropdownMenuScrollPaddingTest](../sveltejs-kit/tests-dropdownmenuscrollpaddingtest.md) |
| 0.32 | 1 | [Tabs](playground-vue-tabs.md) |
| 0.32 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-one-time-password-field-page-page.md) |
| 0.32 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.33 | 1 | [Side](../ng-zorro-ng-zorro-antd/ng-zorro-antd-side.md) |
| 0.33 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.33 | 1 | [Index](playground-react-index.md) |
| 0.33 | 1 | [ComboboxVirtualWithEmptyStates](playground-vue-comboboxvirtualwithemptystates.md) |
| 0.33 | 1 | [NavigationMenuNoViewportDemo](../huntabyte-bits-ui/docs-navigationmenunoviewportdemo.md) |
| 0.33 | 1 | [FooterCol](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footercol.md) |
| 0.33 | 3 | [NavigationMenuDemo](../huntabyte-bits-ui/docs-navigationmenudemo.md), [NavigationMenuDemoForceMount](../huntabyte-bits-ui/docs-navigationmenudemoforcemount.md), [NavigationMenuNoHoverDemo](../huntabyte-bits-ui/docs-navigationmenunohoverdemo.md) |
| 0.33 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.33 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.33 | 1 | [Callout](../leboncoin-spark-web/spark-callout.md) |
| 0.34 | 1 | [CollapsibleHiddenUntilFoundDemo](../huntabyte-bits-ui/docs-collapsiblehiddenuntilfounddemo.md) |
| 0.34 | 1 | [Page · playground-react](playground-react-page.md) |
| 0.34 | 1 | [NzNotificationContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nznotificationcontainer.md) |
| 0.34 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/vue/src/components/Home.vue`
- Read on 2026-12-02
- Fingerprint `20976124f913`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
