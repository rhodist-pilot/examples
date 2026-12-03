---
component: rhodist-pilot/primitives#apps/ssr-testing/app/visually-hidden/page.tsx:Page
name: Page
repository: rhodist-pilot/primitives
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 53.05
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 0.5
  documentation: 0
  i18n: 0
  performance: 0.8571
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - no-known-vulnerabilities
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/tooltip/PurePanel.tsx:PurePanel
  - tailwindlabs/headlessui#playgrounds/react/page-examples/menu/menu-with-framer-motion.tsx:Home
  - tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/component-examples/dropdown.tsx:Home
  - tailwindlabs/headlessui#playgrounds/react/page-examples/combobox/multi-select.tsx:Home
  - tailwindlabs/headlessui#playgrounds/react/page-examples/listbox/multi-select.tsx:Home
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 1ae41a3d03ae
---

# Page

[← all components](../../README.md) · 53.0 · react · rhodist-pilot/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Page
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Page"]{1.000, 0.500, 0.000, 0.000, 0.857, 1.000, 0.500, 0.000, 0.375, 1.000}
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
| Performance | 0.05 | 60% | 1 of 1 | 86% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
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
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                     name "You won't see this:"
└─ VisuallyHidden.Root  name "🙈"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **div** — Text written directly into the component, not through translation.
- (i) **VisuallyHidden.Root** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| VisuallyHidden.Root | `radix-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Page: [0.93, 0.50] radius: 8, color: #1a7f37
    PurePanel: [0.82, 0.90]
    Home · playground-react: [0.68, 0.31]
    Home · playground-react: [0.66, 0.36]
    Home · playground-react +2 tied: [0.55, 0.38]
    Shell: [0.43, 0.36]
    RawPurePanel: [0.35, 0.86]
    CheckboxDemo +1 tied: [0.11, 0.59]
    ToggleDemo: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.04 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.04 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.05 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.07 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.08 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.10 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.10 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.11 | 1 | [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) |
| 0.11 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.11 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.11 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.11 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.12 | 3 | [BorderIllustrationView](../leboncoin-spark-ios/sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-cornerradiusillustrationview.md) |
| 0.12 | 1 | [LabeledSwitchGroupExample](../leboncoin-spark-android/spark-catalog-labeledswitchgroupexample.md) |
| 0.12 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.12 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.12 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.14 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.14 | 1 | [TooltipDemoCustomAnchor](../huntabyte-bits-ui/docs-tooltipdemocustomanchor.md) |
| 0.14 | 1 | [CustomPortalContainer](repo-ssr-testing-customportalcontainer.md) |
| 0.15 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.15 | 2 | [Clipboard](../huntabyte-bits-ui/docs-clipboard.md), [Hammer](../huntabyte-bits-ui/docs-hammer.md) |
| 0.15 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.16 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.16 | 1 | [TailwindIndicator](../huntabyte-bits-ui/docs-tailwindindicator.md) |
| 0.16 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.16 | 1 | [InputOTPSlot](../leboncoin-spark-ios/sparkcomponentinputotp-inputotpslot.md) |
| 0.16 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.16 | 1 | [MeterDemo](../huntabyte-bits-ui/docs-meterdemo.md) |
| 0.16 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-switch-switch-with-pure-tailwind-50fa8f3c-home.md) |
| 0.16 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `apps/ssr-testing/app/visually-hidden/page.tsx`
- Read on 2026-12-02
- Fingerprint `1ae41a3d03ae`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
