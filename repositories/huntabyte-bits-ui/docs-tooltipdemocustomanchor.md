---
component: huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-custom-anchor.svelte:TooltipDemoCustomAnchor
name: TooltipDemoCustomAnchor
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 57.6
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9755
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
  - import-hygiene
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - sveltejs/kit#tests/src/tests/utilities/bits-config/bits-config-dir-inherit-test.svelte:BitsConfigDirInheritTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/toggle-demo.svelte:ToggleDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/switch-demo.svelte:SwitchDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/checkbox-demo.svelte:CheckboxDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/label-demo.svelte:LabelDemo
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: bf41c982494b
---

# TooltipDemoCustomAnchor

[← all components](../../README.md) · 57.6 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TooltipDemoCustomAnchor
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["TooltipDemoCustomAnchor"]{1.000, 0.500, 0.000, 0.000, 0.976, 0.938, 1.000, 0.000, 0.375, 1.000}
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
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 98% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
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
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

8 elements, nested 5 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div                    name "Custom Anchor"
└─ Tooltip.Provider
   └─ Tooltip.Root
      ├─ Tooltip.Trigger
      │  └─ MagicWand
      └─ Tooltip.Content
         └─ div           name "Make some magic!"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **div** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [MagicWand](../haruaki07-phosphor-svelte/m/phosphor-svelte-magicwand.md) | `phosphor-svelte/lib/MagicWand` | 58.8 |
| Tooltip.Content | `bits-ui` | _not audited_ |
| Tooltip.Provider | `bits-ui` | _not audited_ |
| Tooltip.Root | `bits-ui` | _not audited_ |
| Tooltip.Trigger | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TooltipDemoCustomAnchor
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TooltipDemoCustomAnchor: [0.93, 0.50] radius: 8, color: #1a7f37
    BitsConfigDirInheritTest: [0.82, 0.90]
    ToggleDemo: [0.57, 0.50]
    SwitchDemo: [0.53, 0.53]
    CheckboxDemo +1 tied: [0.27, 0.50]
    Home · playground-react: [0.19, 0.40]
    Shell: [0.18, 0.40]
    DateTimePicker: [0.13, 0.74]
    Home · playground-react: [0.08, 0.34]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.04 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.07 | 1 | [ToggleDemo](docs-toggledemo.md) |
| 0.07 | 1 | [SwitchDemo](docs-switchdemo.md) |
| 0.10 | 2 | [CheckboxDemo](docs-checkboxdemo.md), [LabelDemo](docs-labeldemo.md) |
| 0.11 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.11 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.11 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.12 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.12 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.12 | 1 | [OpenInStackblitz](docs-openinstackblitz.md) |
| 0.13 | 1 | [ContextMenuRapidTest](../sveltejs-kit/tests-contextmenurapidtest.md) |
| 0.13 | 1 | [LinkPreviewDemoTransition](docs-linkpreviewdemotransition.md) |
| 0.13 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.14 | 2 | [ContextMenuDemoTransition](docs-contextmenudemotransition.md), [TooltipDemo](docs-tooltipdemo.md) |
| 0.14 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.14 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.14 | 1 | [PopoverHideWhenDetachedTest](../sveltejs-kit/tests-popoverhidewhendetachedtest.md) |
| 0.14 | 1 | [TailwindIndicator](docs-tailwindindicator.md) |
| 0.14 | 3 | [BorderIllustrationView](../leboncoin-spark-ios/sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-cornerradiusillustrationview.md) |
| 0.14 | 1 | [LabeledSwitchGroupExample](../leboncoin-spark-android/spark-catalog-labeledswitchgroupexample.md) |
| 0.14 | 3 | [RadioGroupDemo](docs-radiogroupdemo.md), [RadioGroupDemoDisabled](docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](docs-radiogroupdemoreadonly.md) |
| 0.14 | 1 | [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md) |
| 0.15 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.15 | 1 | [MeterDemo](docs-meterdemo.md) |
| 0.15 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.15 | 1 | [AvatarDemo](docs-avatardemo.md) |
| 0.15 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.15 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.15 | 2 | [SliderDemo](docs-sliderdemo.md), [SliderDemoVertical](docs-sliderdemovertical.md) |
| 0.15 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/tooltip-demo-custom-anchor.svelte`
- Read on 2026-12-02
- Fingerprint `bf41c982494b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
