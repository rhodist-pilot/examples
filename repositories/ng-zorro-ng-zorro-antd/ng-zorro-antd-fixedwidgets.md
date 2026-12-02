---
component: NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/fixed-widgets/fixed-widgets.component.ts:FixedWidgets
name: FixedWidgets
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 0.0.0-NOT-USED
score: 72.42
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 0.9
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: 0.8
  performance: 0.9768
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - pluralization
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression-preview.component.ts:NzCronExpressionPreview
  - NG-ZORRO/ng-zorro-antd#components/message/message-container.component.ts:NzMessageContainer
  - tailwindlabs/headlessui#playgrounds/vue/src/components/Home.vue:Home
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/AdaptativeStack/Illustration/AdaptativeStackIllustrationView.swift:AdaptativeStackIllustrationView
  - tailwindlabs/headlessui#playgrounds/vue/src/components/disclosure/disclosure.vue:Disclosure
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e479d5f74d48
---

# FixedWidgets

[← all components](../../README.md) · 72.4 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FixedWidgets
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["FixedWidgets"]{1.000, 1.000, 1.000, 0.071, 0.000, 0.977, 0.900, 1.000, 0.800, 0.500, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 98% |
| Code Quality | 0.08 | 70% | 6 of 7 | 90% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onThemeChange. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `scripts/site/doc/app/fixed-widgets/fixed-widgets.component.ts:1` | `no-unused-vars` | error | Identifier 'input' is imported but never used. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 4 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div
│  └─ theming-icon
└─ nz-dropdown-menu
   └─ ul
      └─ li          text from prop
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **theming-icon** — Rhodist could not tell what kind of element \<theming-icon> is.
- (~) **nz-dropdown-menu** — Rhodist could not tell what kind of element \<nz-dropdown-menu> is.
- (!) **li** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title FixedWidgets
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FixedWidgets: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCronExpressionPreview: [0.82, 0.41]
    NzMessageContainer: [0.60, 0.35]
    Home · playground-vue: [0.59, 0.33]
    AdaptativeStackIllustrationView: [0.30, 0.58]
    Disclosure: [0.25, 0.30]
    Message: [0.24, 0.10]
    NzNotificationContainer: [0.18, 0.33]
    NotificationContainer: [0.08, 0.21]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.28 | 1 | [NzMessageContainer](ng-zorro-antd-nzmessagecontainer.md) |
| 0.28 | 1 | [Home · playground-vue](../tailwindlabs-headlessui/playground-vue-home.md) |
| 0.29 | 1 | [AdaptativeStackIllustrationView](../leboncoin-spark-ios/sparkdemo-adaptativestackillustrationview.md) |
| 0.30 | 1 | [Disclosure](../tailwindlabs-headlessui/playground-vue-disclosure.md) |
| 0.30 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.30 | 1 | [NzNotificationContainer](ng-zorro-antd-nznotificationcontainer.md) |
| 0.31 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.31 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.31 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.31 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.31 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.31 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |
| 0.32 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.32 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.32 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.32 | 1 | [Month](../tusen-ai-naive-ui/naive-ui-month.md) |
| 0.32 | 1 | [DataTable](../tusen-ai-naive-ui/naive-ui-datatable.md) |
| 0.32 | 1 | [DatePicker](../tusen-ai-naive-ui/naive-ui-datepicker.md) |
| 0.32 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.32 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.32 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.32 | 1 | [Monthrange](../tusen-ai-naive-ui/naive-ui-monthrange.md) |
| 0.32 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.32 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.32 | 1 | [TransferHeader](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |
| 0.32 | 1 | [DropdownMenuScrollPaddingTest](../sveltejs-kit/tests-dropdownmenuscrollpaddingtest.md) |
| 0.32 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-multiple-elements-home.md) |
| 0.32 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.33 | 1 | [TreeNode](../tusen-ai-naive-ui/naive-ui-treenode.md) |
| 0.33 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.33 | 1 | [NzListItemMetaAvatar](ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.33 | 1 | [Datetime](../tusen-ai-naive-ui/naive-ui-datetime.md) |
| 0.33 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.33 | 1 | [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) |
| 0.33 | 1 | [Stepper.Input](../leboncoin-spark-web/spark-ui-components-stepper-input.md) |
| 0.33 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.33 | 1 | [ToggleButton](../tusen-ai-naive-ui/naive-ui-togglebutton.md) |
| 0.33 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scripts/site/doc/app/fixed-widgets/fixed-widgets.component.ts`
- Read on 2026-12-02
- Fingerprint `e479d5f74d48`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
