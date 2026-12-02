---
component: tailwindlabs/headlessui#packages/@headlessui-react/src/components/transition/transition.tsx:TransitionChild
name: TransitionChild
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 2.2.10
score: 72.38
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 0.6992
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8572
  resilience: 0.25
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - input-defaults
  - input-documentation
  - loading-state-handling
  - simple-functions
  - small-files
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
similar:
  - radix-ui/primitives#packages/react/form/src/form.tsx:FormValidityState
  - ant-design/ant-design#components/table/InternalTable.tsx:InternalTable
  - tusen-ai/naive-ui#src/upload/src/UploadTrigger.tsx:UploadTrigger
  - tusen-ai/naive-ui#src/tabs/src/Tab.tsx:Tab
  - tusen-ai/naive-ui#src/tree/src/TreeNode.tsx:TreeNode
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: ecf26e54ae51
---

# TransitionChild

[← all components](../../README.md) · 72.4 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TransitionChild
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TransitionChild"]{1.000, 0.833, 0.071, 0.800, 0.857, 0.699, 1.000, 0.250, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 80% |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 4 of 6 | 70%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 25%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: show, appear. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 53 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| File size | Code Quality | 70% | The component is small enough to read in one sitting. | The component is 483 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 38% | Raw bundle is 34425 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/@headlessui-react/src/components/transition/transition.tsx:416` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'start', and 'end' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ TransitionRoot           when hasTransitionContext is false and hasOpenClosedContext is true
└─ InternalTransitionChild  when hasTransitionContext is true or hasOpenClosedContext is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Fragment](../sveltejs-svelte/svelte-fragment.md) | `react` | 53.2 |
| InternalTransitionChild | — | _not audited_ |
| [TransitionRoot](headlessui-vue-transitionroot.md) | — | 76.4 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TransitionChild
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TransitionChild: [0.93, 0.50] radius: 8, color: #1a7f37
    FormValidityState: [0.82, 0.35]
    InternalTable: [0.52, 0.69]
    UploadTrigger: [0.25, 0.35]
    Tab: [0.19, 0.27]
    TreeNode: [0.16, 0.10]
    RemoveScroll: [0.10, 0.59]
    RefOptionList: [0.09, 0.32]
    PurePanel: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [FormValidityState](../radix-ui-primitives/radix-ui-react-form-formvaliditystate.md) |
| 0.18 | 1 | [InternalTable](../ant-design-ant-design/antd-internaltable.md) |
| 0.20 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.20 | 1 | [Tab](../tusen-ai-naive-ui/naive-ui-tab.md) |
| 0.20 | 1 | [TreeNode](../tusen-ai-naive-ui/naive-ui-treenode.md) |
| 0.21 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.21 | 1 | [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) |
| 0.21 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.21 | 3 | [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.21 | 1 | [Home · playground-react](playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.21 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.21 | 1 | [FormField](../radix-ui-primitives/radix-ui-react-form-formfield.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.21 | 1 | [Page · playground-react](playground-react-page.md) |
| 0.21 | 1 | [ProgressBarContentViewDeprecated](../leboncoin-spark-ios/sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.22 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.22 | 2 | [MenuLabel](../radix-ui-primitives/radix-ui-react-menu-menulabel.md), [ProgressIndicator](../radix-ui-primitives/radix-ui-react-progress-progressindicator.md) |
| 0.22 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.22 | 1 | [Shell](playground-react-shell.md) |
| 0.22 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.22 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.23 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.23 | 2 | [SandpackLayout · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpacklayout.md), [SandpackLayout · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpacklayout.md) |
| 0.23 | 1 | [ContextMenuTrigger](../radix-ui-primitives/radix-ui-react-context-menu-contextmenutrigger.md) |
| 0.23 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.23 | 1 | [PopoverButton](headlessui-react-popoverbutton.md) |
| 0.23 | 2 | [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md), [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) |
| 0.23 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.23 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.23 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.23 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.23 | 1 | [FocusTrap](headlessui-react-focustrap.md) |
| 0.23 | 1 | [LabeledSwitchGroupExample](../leboncoin-spark-android/spark-catalog-labeledswitchgroupexample.md) |
| 0.23 | 1 | [BorderIllustrationView](../leboncoin-spark-ios/sparkdemo-borderillustrationview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-react/src/components/transition/transition.tsx`
- Read on 2026-12-02
- Fingerprint `ecf26e54ae51`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
