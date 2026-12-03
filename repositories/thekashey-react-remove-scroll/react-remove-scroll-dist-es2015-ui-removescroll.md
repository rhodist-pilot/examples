---
component: theKashey/react-remove-scroll#dist/es2015/UI.js:RemoveScroll
name: RemoveScroll
repository: theKashey/react-remove-scroll
origin: installed
owner: thekashey@gmail.com
ownerSource: manifest
version: 2.7.2
score: 76.05
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9167
  composition: 0.375
  dependencies: 1
  documentation: 0.6333
  i18n: 1
  performance: 0.8572
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 7
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - style-overrides
  - test-existence
similar:
  - react-component/select#es/OptionList.js:RefOptionList
  - tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/component-examples/dropdown.tsx:Home
  - rhodist-pilot/primitives#apps/ssr-testing/app/visually-hidden/page.tsx:Page
  - tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/full-page-examples/full-page-transition.tsx:Shell
  - tailwindlabs/headlessui#playgrounds/react/page-examples/menu/menu-with-framer-motion.tsx:Home
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 81cb10597f11
---

# RemoveScroll

[← all components](../../README.md) · 76.0 · react · theKashey/react-remove-scroll

**Author:** <thekashey@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title RemoveScroll
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["RemoveScroll"]{1.000, 1.000, 0.633, 0.000, 0.857, 0.917, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 4 of 6 | 63%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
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
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 2 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ SideCar      when enabled is true
└─ Container    text from prop  ·  when forwardProps is false
   └─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title RemoveScroll
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RemoveScroll: [0.93, 0.50] radius: 8, color: #1a7f37
    RefOptionList · rc-component/select: [0.82, 0.37]
    Home · playground-react: [0.58, 0.13]
    Page: [0.47, 0.21]
    Shell: [0.45, 0.13]
    Home · playground-react: [0.44, 0.10]
    PurePanel: [0.42, 0.45]
    Home · playground-react +2 tied: [0.20, 0.14]
    RawPurePanel: [0.08, 0.43]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.10 | 1 | [RefOptionList · @rc-component/select](../react-component-select/rc-component-select-refoptionlist.md) |
| 0.10 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.11 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.11 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.11 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.11 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.12 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.12 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.13 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.14 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.14 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.14 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.14 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.14 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.14 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.14 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.15 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.15 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.15 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.15 | 1 | [RefOptionList · @rc-component/tree-select](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.16 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.16 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.16 | 1 | [TooltipDemoCustomAnchor](../huntabyte-bits-ui/docs-tooltipdemocustomanchor.md) |
| 0.16 | 1 | [LabeledSwitchGroupExample](../leboncoin-spark-android/spark-catalog-labeledswitchgroupexample.md) |
| 0.16 | 1 | [FormFieldDynamicUIView](../leboncoin-spark-ios/spark-formfielddynamicuiview.md) |
| 0.16 | 1 | [Group](../framer-motion/framer-motion-group.md) |
| 0.16 | 3 | [BorderIllustrationView](../leboncoin-spark-ios/sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-cornerradiusillustrationview.md) |
| 0.16 | 1 | [Disclosure](../tailwindlabs-headlessui/playground-vue-disclosure.md) |
| 0.16 | 1 | [Item](../framer-motion/framer-motion-item.md) |
| 0.17 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.17 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.17 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.17 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.17 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/es2015/UI.js`
- Read on 2026-12-02
- Fingerprint `81cb10597f11`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
