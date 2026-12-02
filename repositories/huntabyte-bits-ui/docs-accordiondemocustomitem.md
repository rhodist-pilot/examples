---
component: huntabyte/bits-ui#docs/src/lib/components/demos/accordion-demo-custom-item.svelte:AccordionDemoCustomItem
name: AccordionDemoCustomItem
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 52.01
dimensions:
  accessibility: null
  api-design: 0.2
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9878
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - test-existence
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-custom.svelte:TooltipDemoCustom
  - sveltejs/kit#tests/src/tests/dialog/dialog-tooltip-test.svelte:DialogTooltipTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/meter-demo-custom.svelte:MeterDemoCustom
  - huntabyte/bits-ui#docs/src/lib/components/demos/progress-demo-custom.svelte:ProgressDemoCustom
  - huntabyte/bits-ui#docs/src/lib/components/toc/toc.svelte:Toc
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d0bfda9462da
---

# AccordionDemoCustomItem

[← all components](../../README.md) · 52.0 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title AccordionDemoCustomItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["AccordionDemoCustomItem"]{1.000, 0.200, 0.000, 0.000, 0.988, 0.938, 1.000, 0.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 20%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 99% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, content. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: title, content. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

7 elements, nested 5 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Accordion.Item
├─ Accordion.Header
│  └─ Accordion.Trigger  text from computed
│     └─ span
│        └─ CaretDown
└─ Accordion.Content
   └─ div                text from computed
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Accordion.Content | `bits-ui` | _not audited_ |
| Accordion.Header | `bits-ui` | _not audited_ |
| [Accordion.Item](../leboncoin-spark-web/spark-ui-components-accordion-item.md) | `bits-ui` | 81.5 |
| Accordion.Trigger | `bits-ui` | _not audited_ |
| [CaretDown](../haruaki07-phosphor-svelte/c/phosphor-svelte-caretdown.md) | `phosphor-svelte/lib/CaretDown` | 58.8 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title AccordionDemoCustomItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    AccordionDemoCustomItem: [0.93, 0.50] radius: 8, color: #1a7f37
    TooltipDemoCustom: [0.82, 0.59]
    DialogTooltipTest: [0.77, 0.90]
    MeterDemoCustom +1 tied: [0.72, 0.60]
    Toc: [0.55, 0.69]
    ToolbarDemo: [0.48, 0.61]
    DataAttrsValueContentMobile: [0.32, 0.67]
    DialogDemoNested: [0.09, 0.62]
    CssVarsDetailsMobile: [0.08, 0.77]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [TooltipDemoCustom](docs-tooltipdemocustom.md) |
| 0.14 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.14 | 2 | [MeterDemoCustom](docs-meterdemocustom.md), [ProgressDemoCustom](docs-progressdemocustom.md) |
| 0.15 | 1 | [Toc](docs-toc.md) |
| 0.15 | 1 | [ToolbarDemo](docs-toolbardemo.md) |
| 0.16 | 1 | [DataAttrsValueContentMobile](docs-dataattrsvaluecontentmobile.md) |
| 0.16 | 1 | [DialogDemoNested](docs-dialogdemonested.md) |
| 0.16 | 1 | [CssVarsDetailsMobile](docs-cssvarsdetailsmobile.md) |
| 0.17 | 1 | [MenubarMenuTest](../sveltejs-kit/tests-menubarmenutest.md) |
| 0.17 | 1 | [CommandRerenderTest](../sveltejs-kit/tests-commandrerendertest.md) |
| 0.17 | 1 | [AccordionDemo](docs-accordiondemo.md) |
| 0.18 | 1 | [TooltipDemoDelayDuration](docs-tooltipdemodelayduration.md) |
| 0.18 | 1 | [LinkPreviewDemoTransition](docs-linkpreviewdemotransition.md) |
| 0.18 | 2 | [ComboboxDemo](docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) |
| 0.18 | 2 | [ContextMenuDemoTransition](docs-contextmenudemotransition.md), [TooltipDemo](docs-tooltipdemo.md) |
| 0.18 | 2 | [SliderDemo](docs-sliderdemo.md), [SliderDemoVertical](docs-sliderdemovertical.md) |
| 0.18 | 1 | [AccordionTestIsolated](../sveltejs-kit/tests-accordiontestisolated.md) |
| 0.19 | 1 | [MeterDemo](docs-meterdemo.md) |
| 0.19 | 1 | [AvatarDemo](docs-avatardemo.md) |
| 0.19 | 1 | [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md) |
| 0.19 | 1 | [Combobox](docs-combobox.md) |
| 0.19 | 3 | [RadioGroupDemo](docs-radiogroupdemo.md), [RadioGroupDemoDisabled](docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](docs-radiogroupdemoreadonly.md) |
| 0.19 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.19 | 1 | [LightSwitch](docs-lightswitch.md) |
| 0.20 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.20 | 1 | [Callout](docs-callout.md) |
| 0.20 | 1 | [InputOTPSlot](../leboncoin-spark-ios/sparkcomponentinputotp-inputotpslot.md) |
| 0.20 | 1 | [ProgressDemo](docs-progressdemo.md) |
| 0.20 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.20 | 2 | [DataAttrsValueContent](docs-dataattrsvaluecontent.md), [PropsTypeContent](docs-propstypecontent.md) |
| 0.20 | 1 | [PropsTypeContentMobile](docs-propstypecontentmobile.md) |
| 0.20 | 1 | [TooltipDemoTether](docs-tooltipdemotether.md) |
| 0.20 | 1 | [SwitchOff](docs-switchoff.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/accordion-demo-custom-item.svelte`
- Read on 2026-12-02
- Fingerprint `d0bfda9462da`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
