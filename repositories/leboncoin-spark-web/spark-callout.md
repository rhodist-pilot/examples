---
component: leboncoin/spark-web#documentation/helpers/Callout/index.tsx:Callout
name: Callout
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 57.51
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.9316
  composition: 0.75
  dependencies: 0.2972
  documentation: 0.0714
  i18n: 0.6667
  performance: 0.4286
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - license-compatibility
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#playgrounds/vue/src/components/disclosure/disclosure.vue:Disclosure
  - tusen-ai/naive-ui#src/message/src/Message.tsx:Message
  - tailwindlabs/headlessui#playgrounds/react/page-examples/disclosure/disclosure.tsx:Home
  - tusen-ai/naive-ui#src/collapse/src/CollapseItem.tsx:CollapseItem
  - ant-design/ant-design#components/popover/PurePanel.tsx:RawPurePanel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5fd48992ee3e
---

# Callout

[← all components](../../README.md) · 57.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Callout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Callout"]{1.000, 0.600, 0.071, 0.000, 0.429, 0.932, 0.297, 0.667, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 1 · 3 could not be checked | 43%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 93% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 30%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title. |
| License compatibility | Dependencies | 0% | Every dependency carries a license the organization allows. | Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

20 elements, nested 6 deep: 0 interactive, 5 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ div
   ├─ div                      text from computed
   │  ├─ Fragment              when kind is 'info'
   │  │  └─ Icon
   │  │     └─ InfoOutline
   │  ├─ Fragment              when kind is 'error'
   │  │  └─ Icon
   │  │     └─ AlertOutline
   │  ├─ Fragment              when kind is 'success'
   │  │  └─ Icon
   │  │     └─ Check
   │  ├─ Fragment              when kind is 'tip'
   │  │  └─ Icon
   │  │     └─ IdeaOutline
   │  └─ Fragment              when kind is 'warning'
   │     └─ Icon
   │        └─ WarningOutline
   └─ div                      text from prop
      └─ children              text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [AlertOutline](spark-ui-icons-alertoutline.md) | `@spark-ui/icons/AlertOutline` | 61.9 |
| Check | `@spark-ui/icons/Check` | _not audited_ |
| Icon | `@spark-ui/components/icon` | _not audited_ |
| [IdeaOutline](spark-ui-icons-ideaoutline.md) | `@spark-ui/icons/IdeaOutline` | 61.9 |
| [InfoOutline](spark-ui-icons-infooutline.md) | `@spark-ui/icons/InfoOutline` | 61.9 |
| [WarningOutline](spark-ui-icons-warningoutline.md) | `@spark-ui/icons/WarningOutline` | 61.9 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Callout
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Callout: [0.93, 0.50] radius: 8, color: #1a7f37
    Disclosure: [0.82, 0.69]
    Message: [0.47, 0.42]
    Home · playground-react: [0.44, 0.41]
    CollapseItem: [0.44, 0.65]
    RawPurePanel: [0.18, 0.90]
    Shell: [0.12, 0.41]
    Result: [0.11, 0.73]
    TooltipDemoCustomAnchor: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [Disclosure](../tailwindlabs-headlessui/playground-vue-disclosure.md) |
| 0.21 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.21 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.21 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.23 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.23 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.23 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.23 | 1 | [TooltipDemoCustomAnchor](../huntabyte-bits-ui/docs-tooltipdemocustomanchor.md) |
| 0.23 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.23 | 1 | [DropdownMenuScrollPaddingTest](../sveltejs-kit/tests-dropdownmenuscrollpaddingtest.md) |
| 0.24 | 1 | [Monthrange](../tusen-ai-naive-ui/naive-ui-monthrange.md) |
| 0.24 | 1 | [Datetime](../tusen-ai-naive-ui/naive-ui-datetime.md) |
| 0.24 | 1 | [CardToggle](../huntabyte-bits-ui/docs-cardtoggle.md) |
| 0.24 | 1 | [OpenInStackblitz](../huntabyte-bits-ui/docs-openinstackblitz.md) |
| 0.24 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.24 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.24 | 1 | [TreeNode](../tusen-ai-naive-ui/naive-ui-treenode.md) |
| 0.24 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.24 | 1 | [InputOTP.Group](spark-ui-components-inputotp-group.md) |
| 0.24 | 1 | [Daterange](../tusen-ai-naive-ui/naive-ui-daterange.md) |
| 0.24 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.24 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.24 | 2 | [Error · next](../vercel-next-js/next-error.md), [Error · next](../vercel-next-js/next-error.md) |
| 0.24 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.25 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.25 | 1 | [PageHeader](../tusen-ai-naive-ui/naive-ui-pageheader.md) |
| 0.25 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.25 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-select-page-page.md) |
| 0.25 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.25 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.25 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.25 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.25 | 1 | [Month](../tusen-ai-naive-ui/naive-ui-month.md) |
| 0.25 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-one-time-password-field-page-page.md) |
| 0.25 | 1 | [TooltipDemoCustom](../huntabyte-bits-ui/docs-tooltipdemocustom.md) |
| 0.25 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.25 | 1 | [InputOTP.Separator](spark-ui-components-inputotp-separator.md) |
| 0.26 | 1 | [TransferHeader](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `documentation/helpers/Callout/index.tsx`
- Read on 2026-12-02
- Fingerprint `5fd48992ee3e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
