---
component: huntabyte/bits-ui#docs/src/lib/components/homepage/home-switch.svelte:HomeSwitch
name: HomeSwitch
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 64.5
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.9698
  resilience: 1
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
  - input-documentation
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/switch-demo-custom.svelte:SwitchDemoCustom
  - huntabyte/bits-ui#docs/src/lib/components/demos/checkbox-demo-custom.svelte:CheckboxDemoCustom
  - leboncoin/spark-web#packages/components/src/stepper/StepperInput.tsx:Stepper.Input
  - leboncoin/spark-web#packages/components/src/input-otp/InputOTPSeparator.tsx:InputOTP.Separator
  - leboncoin/spark-web#packages/components/src/input-otp/InputOTPGroup.tsx:InputOTP.Group
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b65ceafb0044
---

# HomeSwitch

[← all components](../../README.md) · 64.5 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title HomeSwitch
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["HomeSwitch"]{1.000, 0.500, 0.000, 0.000, 0.970, 0.938, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 97% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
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
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: checked, ref. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: checked, ref. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

5 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ Switch.Root
   └─ Switch.Thumb
      ├─ Play
      └─ Pause
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Pause](../haruaki07-phosphor-svelte/p/phosphor-svelte-pause.md) | `phosphor-svelte/lib/Pause` | 58.8 |
| [Play](../haruaki07-phosphor-svelte/p/phosphor-svelte-play.md) | `phosphor-svelte/lib/Play` | 58.8 |
| Switch.Root | `bits-ui` | _not audited_ |
| Switch.Thumb | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [CardTimer](docs-cardtimer.md) | 50.5 |

## How it compares

```mermaid
quadrantChart
    title HomeSwitch
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    HomeSwitch: [0.93, 0.50] radius: 8, color: #1a7f37
    SwitchDemoCustom: [0.82, 0.35]
    CheckboxDemoCustom: [0.79, 0.34]
    Stepper.Input: [0.32, 0.70]
    InputOTP.Separator: [0.31, 0.88]
    InputOTP.Group: [0.19, 0.90]
    Col: [0.15, 0.54]
    AccordionDemoCustom: [0.12, 0.33]
    DropdownRenderOption: [0.08, 0.37]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [SwitchDemoCustom](docs-switchdemocustom.md) |
| 0.14 | 1 | [CheckboxDemoCustom](docs-checkboxdemocustom.md) |
| 0.19 | 1 | [Stepper.Input](../leboncoin-spark-web/spark-ui-components-stepper-input.md) |
| 0.19 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.20 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.21 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.21 | 1 | [AccordionDemoCustom](docs-accordiondemocustom.md) |
| 0.21 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.21 | 1 | [SwitchDemo](docs-switchdemo.md) |
| 0.21 | 1 | [ScrollAreaViewport](bits-ui-scrollareaviewport.md) |
| 0.21 | 1 | [SegmentedGauge.Track](../leboncoin-spark-web/spark-ui-components-segmentedgauge-track.md) |
| 0.22 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.22 | 1 | [CommandGroupItems](bits-ui-commandgroupitems.md) |
| 0.22 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.22 | 1 | [ToggleDemo](docs-toggledemo.md) |
| 0.22 | 1 | [Steps](docs-steps.md) |
| 0.22 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.22 | 1 | [TooltipDemoCustom](docs-tooltipdemocustom.md) |
| 0.22 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.22 | 1 | [AspectRatio](bits-ui-aspectratio.md) |
| 0.22 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.22 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.22 | 2 | [CheckboxDemo](docs-checkboxdemo.md), [LabelDemo](docs-labeldemo.md) |
| 0.22 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.22 | 1 | [TooltipDemoCustomAnchor](docs-tooltipdemocustomanchor.md) |
| 0.22 | 2 | [InputGroup.LeadingAddon](../leboncoin-spark-web/spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](../leboncoin-spark-web/spark-ui-components-inputgroup-trailingaddon.md) |
| 0.22 | 1 | [AlertDescription](docs-alertdescription.md) |
| 0.22 | 1 | [PreviewSwitch](docs-previewswitch.md) |
| 0.23 | 3 | [DatePickerContent](bits-ui-datepickercontent.md), [DatePickerContentStatic](bits-ui-datepickercontentstatic.md), [FloatingLayerArrow](bits-ui-floatinglayerarrow.md) |
| 0.23 | 1 | [ScrollAreaThumb](bits-ui-scrollareathumb.md) |
| 0.23 | 3 | [MenuArrow](bits-ui-menuarrow.md), [PopoverArrow](bits-ui-popoverarrow.md), [TooltipArrow](bits-ui-tooltiparrow.md) |
| 0.23 | 1 | [ScrollAreaCorner](bits-ui-scrollareacorner.md) |
| 0.23 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.23 | 1 | [SelectHiddenInput](bits-ui-selecthiddeninput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/homepage/home-switch.svelte`
- Read on 2026-12-02
- Fingerprint `b65ceafb0044`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
