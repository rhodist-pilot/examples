---
component: huntabyte/bits-ui#docs/src/lib/components/homepage/card-toggle.svelte:CardToggle
name: CardToggle
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 58.43
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9375
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9576
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - import-hygiene
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/checkbox-demo-group.svelte:CheckboxDemoGroup
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-custom-anchor.svelte:TooltipDemoCustomAnchor
  - coderhaoxin/react-flatpickr#lib/index.js:DateTimePicker
  - sveltejs/kit#tests/src/tests/utilities/bits-config/bits-config-dir-inherit-test.svelte:BitsConfigDirInheritTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/toggle-demo.svelte:ToggleDemo
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 548804818a03
---

# CardToggle

[← all components](../../README.md) · 58.4 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CardToggle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["CardToggle"]{1.000, 0.500, 0.000, 0.000, 0.958, 0.938, 1.000, 0.000, 0.625, 1.000}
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
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 96% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

18 elements, nested 5 deep: 0 interactive, 0 shown only under a condition, and 4 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div
├─ div
├─ div
├─ div
├─ div
├─ div
└─ div
   └─ Tabs.Root
      ├─ Tabs.List
      │  ├─ Tabs.Trigger  "Follow"
      │  └─ Tabs.Trigger  "Other"
      ├─ Tabs.Content
      │  ├─ slot          slot: UserListItem
      │  └─ slot          slot: UserListItem
      └─ Tabs.Content
         ├─ slot          slot: UserListItem
         └─ slot          slot: UserListItem
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Tabs.Trigger** — Text written directly into the component, not through translation.
- (i) **Tabs.Trigger** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Tabs.Content](../leboncoin-spark-web/spark-ui-components-tabs-content.md) | `bits-ui` | 83.2 |
| [Tabs.List](../leboncoin-spark-web/spark-ui-components-tabs-list.md) | `bits-ui` | 82.7 |
| Tabs.Root | `bits-ui` | _not audited_ |
| [Tabs.Trigger](../leboncoin-spark-web/spark-ui-components-tabs-trigger.md) | `bits-ui` | 83.1 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title CardToggle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CardToggle: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxDemoGroup: [0.82, 0.50]
    TooltipDemoCustomAnchor: [0.70, 0.47]
    DateTimePicker: [0.65, 0.72]
    BitsConfigDirInheritTest: [0.52, 0.90]
    ToggleDemo: [0.20, 0.47]
    SwitchDemo: [0.18, 0.50]
    CopyPageDropdown: [0.16, 0.61]
    TooltipDemoGroup: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [CheckboxDemoGroup](docs-checkboxdemogroup.md) |
| 0.16 | 1 | [TooltipDemoCustomAnchor](docs-tooltipdemocustomanchor.md) |
| 0.17 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.17 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.19 | 1 | [ToggleDemo](docs-toggledemo.md) |
| 0.19 | 1 | [SwitchDemo](docs-switchdemo.md) |
| 0.19 | 1 | [CopyPageDropdown](docs-copypagedropdown.md) |
| 0.19 | 1 | [TooltipDemoGroup](docs-tooltipdemogroup.md) |
| 0.19 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.20 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.20 | 2 | [CheckboxDemo](docs-checkboxdemo.md), [LabelDemo](docs-labeldemo.md) |
| 0.20 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.20 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.20 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.21 | 1 | [CommandWrapper](docs-commandwrapper.md) |
| 0.21 | 1 | [OpenInStackblitz](docs-openinstackblitz.md) |
| 0.21 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.21 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.21 | 1 | [ContextMenuRapidTest](../sveltejs-kit/tests-contextmenurapidtest.md) |
| 0.21 | 1 | [LinkPreviewDemoTransition](docs-linkpreviewdemotransition.md) |
| 0.21 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.21 | 2 | [AnimatedButtons](../leboncoin-spark-web/spark-animatedbuttons.md), [Carousel.Viewport](../leboncoin-spark-web/spark-ui-components-carousel-viewport.md) |
| 0.21 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.21 | 3 | [RadioGroupDemo](docs-radiogroupdemo.md), [RadioGroupDemoDisabled](docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](docs-radiogroupdemoreadonly.md) |
| 0.21 | 1 | [Steps](docs-steps.md) |
| 0.21 | 1 | [PopoverHideWhenDetachedTest](../sveltejs-kit/tests-popoverhidewhendetachedtest.md) |
| 0.22 | 2 | [ContextMenuDemoTransition](docs-contextmenudemotransition.md), [TooltipDemo](docs-tooltipdemo.md) |
| 0.22 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.22 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.22 | 1 | [TailwindIndicator](docs-tailwindindicator.md) |
| 0.22 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.22 | 1 | [StackblitzDemoLayout](docs-stackblitzdemolayout.md) |
| 0.22 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.22 | 1 | [AlertDescription](docs-alertdescription.md) |
| 0.22 | 1 | [MeterDemo](docs-meterdemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/homepage/card-toggle.svelte`
- Read on 2026-12-02
- Fingerprint `548804818a03`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
