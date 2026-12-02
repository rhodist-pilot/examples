---
component: ant-design/ant-design#components/popover/PurePanel.tsx:RawPurePanel
name: RawPurePanel
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 70.14
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: null
  security: 1
  testing: 0.58
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - style-overrides
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#playgrounds/react/page-examples/menu/menu-with-framer-motion.tsx:Home
  - tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/component-examples/dropdown.tsx:Home
  - ant-design/ant-design#components/tooltip/PurePanel.tsx:PurePanel
  - rhodist-pilot/primitives#apps/ssr-testing/app/visually-hidden/page.tsx:Page
  - tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/full-page-examples/full-page-transition.tsx:Shell
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9e997d374cc7
---

# RawPurePanel

[← all components](../../README.md) · 70.1 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title RawPurePanel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["RawPurePanel"]{1.000, 0.750, 0.143, 0.580, 0.500, 1.000, 1.000, 0.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 58%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: hashId. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div
└─ Popup       text from computed
   └─ Overlay  when children is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Overlay | — | _not audited_ |
| [Popup](../react-component-trigger/rc-component-trigger-popup.md) | `@rc-component/tooltip` | 60.2 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [PurePanel](antd-components-popover-purepanel-purepanel.md) | 78.2 |

## How it compares

```mermaid
quadrantChart
    title RawPurePanel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RawPurePanel: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.82, 0.10]
    Home · playground-react: [0.73, 0.14]
    PurePanel: [0.71, 0.55]
    Page · repo/ssr-testing: [0.65, 0.22]
    Shell: [0.65, 0.14]
    Home · playground-react +2 tied: [0.49, 0.18]
    Home · playground-react: [0.30, 0.14]
    ToggleDemo: [0.08, 0.21]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.06 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.07 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.07 | 1 | [PurePanel](antd-components-tooltip-purepanel-purepanel.md) |
| 0.08 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.08 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.09 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.10 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.12 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.12 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.12 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.12 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.12 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.13 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.13 | 1 | [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) |
| 0.13 | 1 | [OpenInStackblitz](../huntabyte-bits-ui/docs-openinstackblitz.md) |
| 0.13 | 1 | [TooltipDemoCustomAnchor](../huntabyte-bits-ui/docs-tooltipdemocustomanchor.md) |
| 0.14 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.14 | 1 | [LabeledSwitchGroupExample](../leboncoin-spark-android/spark-catalog-labeledswitchgroupexample.md) |
| 0.14 | 3 | [BorderIllustrationView](../leboncoin-spark-ios/sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-cornerradiusillustrationview.md) |
| 0.14 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.15 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.16 | 2 | [Clipboard](../huntabyte-bits-ui/docs-clipboard.md), [Hammer](../huntabyte-bits-ui/docs-hammer.md) |
| 0.16 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.16 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.16 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.16 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.16 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.17 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.17 | 1 | [MeterDemo](../huntabyte-bits-ui/docs-meterdemo.md) |
| 0.17 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.17 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-one-time-password-field-page-page.md) |
| 0.17 | 1 | [Disclosure](../tailwindlabs-headlessui/playground-vue-disclosure.md) |
| 0.17 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-switch-switch-with-pure-tailwind-50fa8f3c-home.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/popover/PurePanel.tsx`
- Read on 2026-12-02
- Fingerprint `9e997d374cc7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
