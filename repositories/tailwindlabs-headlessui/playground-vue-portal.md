---
component: tailwindlabs/headlessui#playgrounds/vue/src/components/portal/portal.vue:Portal
name: Portal
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 63.53
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 0.8639
  documentation: 0
  i18n: 0
  performance: 0.7778
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - small-dependency-tree
  - state-coverage
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#playgrounds/vue/src/Layout.vue:Layout
  - tailwindlabs/headlessui#playgrounds/vue/src/components/switch/switch.vue:Switch
  - tailwindlabs/headlessui#playgrounds/react/app/layout-chrome.tsx:LayoutChrome
  - tailwindlabs/headlessui#playgrounds/vue/src/components/disclosure/disclosure.vue:Disclosure
  - react-component/tree-select#es/OptionList.js:RefOptionList
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 4f8307e41e92
---

# Portal

[← all components](../../README.md) · 63.5 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Portal
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Portal"]{1.000, 1.000, 0.000, 0.000, 0.778, 1.000, 0.864, 0.000, 0.750, 1.000}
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
| Performance | 0.05 | 60% | 2 of 3 · 1 could not be checked | 78% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 86% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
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
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 10 runtime dependencies against a threshold of 3. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 4 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency tree size | Dependencies | 59% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 79 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 6 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ div
   └─ main
      ├─ aside        "A"
      ├─ PortalGroup
      │  ├─ section
      │  │  └─ span   name "B"
      │  └─ Portal    name "Next to A"
      └─ Portal       name "I am in the portal root"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **aside** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **Portal** — Text written directly into the component, not through translation.
- (i) **Portal** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Portal](headlessui-vue-portal.md) | `@headlessui/vue` | 78.2 |
| [PortalGroup](headlessui-vue-portalgroup.md) | `@headlessui/vue` | 75.7 |

## How it compares

```mermaid
quadrantChart
    title Portal
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Portal: [0.93, 0.50] radius: 8, color: #1a7f37
    Layout: [0.82, 0.47]
    Switch: [0.67, 0.49]
    LayoutChrome: [0.53, 0.10]
    Disclosure: [0.28, 0.50]
    RefOptionList: [0.24, 0.75]
    SimpleTabs: [0.24, 0.59]
    Page: [0.17, 0.37]
    LogLoader: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [Layout](playground-vue-layout.md) |
| 0.24 | 1 | [Switch](playground-vue-switch.md) |
| 0.25 | 1 | [LayoutChrome](playground-react-layoutchrome.md) |
| 0.27 | 1 | [Disclosure](playground-vue-disclosure.md) |
| 0.27 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.27 | 1 | [SimpleTabs](playground-vue-simpletabs.md) |
| 0.27 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.28 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.28 | 1 | [A11yFileUpload](../leboncoin-spark-web/spark-a11yfileupload.md) |
| 0.28 | 1 | [RadioGroupScrollLayoutTest](../sveltejs-kit/tests-radiogroupscrolllayouttest.md) |
| 0.28 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.28 | 1 | [Menu](playground-vue-menu.md) |
| 0.28 | 1 | [ConfirmContent](../ant-design-ant-design/antd-confirmcontent.md) |
| 0.28 | 1 | [ComboboxVirtualized](playground-vue-comboboxvirtualized.md) |
| 0.28 | 1 | [MenuWithTransition](playground-vue-menuwithtransition.md) |
| 0.28 | 1 | [A11yProgress](../leboncoin-spark-web/spark-a11yprogress.md) |
| 0.29 | 1 | [Home · playground-react](playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.30 | 1 | [ContextMenuTrigger](../radix-ui-primitives/radix-ui-react-context-menu-contextmenutrigger.md) |
| 0.30 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.30 | 1 | [MeterDemo](../huntabyte-bits-ui/docs-meterdemo.md) |
| 0.30 | 2 | [Home · playground-react](playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.30 | 2 | [DataAttrsValueContent](../huntabyte-bits-ui/docs-dataattrsvaluecontent.md), [PropsTypeContent](../huntabyte-bits-ui/docs-propstypecontent.md) |
| 0.30 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.30 | 1 | [CollapsibleHiddenUntilFoundDemo](../huntabyte-bits-ui/docs-collapsiblehiddenuntilfounddemo.md) |
| 0.30 | 1 | [A11yTextLink](../leboncoin-spark-web/spark-a11ytextlink.md) |
| 0.30 | 1 | [A11yCollapsible](../leboncoin-spark-web/spark-a11ycollapsible.md) |
| 0.30 | 3 | [ComboboxCountries](playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) |
| 0.30 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-multiple-elements-home.md) |
| 0.30 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.30 | 1 | [ProgressDemo](../huntabyte-bits-ui/docs-progressdemo.md) |
| 0.31 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.31 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.31 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.31 | 1 | [SeparatorDemo](../huntabyte-bits-ui/docs-separatordemo.md) |
| 0.31 | 1 | [TimelineItem](../tusen-ai-naive-ui/naive-ui-timelineitem.md) |
| 0.31 | 1 | [RadioGroupPopoverTest](../sveltejs-kit/tests-radiogrouppopovertest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/vue/src/components/portal/portal.vue`
- Read on 2026-12-02
- Fingerprint `4f8307e41e92`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
