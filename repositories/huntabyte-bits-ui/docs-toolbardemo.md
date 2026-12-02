---
component: huntabyte/bits-ui#docs/src/lib/components/demos/toolbar-demo.svelte:ToolbarDemo
name: ToolbarDemo
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 57.16
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9055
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
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/data-attrs/data-attrs-value-content-mobile.svelte:DataAttrsValueContentMobile
  - huntabyte/bits-ui#docs/src/lib/components/toc/toc.svelte:Toc
  - sveltejs/kit#tests/src/tests/dialog/dialog-tooltip-test.svelte:DialogTooltipTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/dialog-demo-nested.svelte:DialogDemoNested
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/css-vars/css-vars-details-mobile.svelte:CssVarsDetailsMobile
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0ee7a515ab38
---

# ToolbarDemo

[← all components](../../README.md) · 57.2 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ToolbarDemo
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["ToolbarDemo"]{1.000, 0.500, 0.000, 0.000, 0.905, 0.938, 1.000, 0.000, 0.375, 1.000}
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
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 91% |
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
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

21 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Toolbar.Root
├─ Toolbar.Group
│  ├─ Toolbar.GroupItem
│  │  └─ TextB
│  ├─ Toolbar.GroupItem
│  │  └─ TextItalic
│  └─ Toolbar.GroupItem
│     └─ TextStrikethrough
├─ Separator.Root
├─ Toolbar.Group
│  ├─ Toolbar.GroupItem
│  │  └─ TextAlignLeft
│  ├─ Toolbar.GroupItem
│  │  └─ TextAlignCenter
│  └─ Toolbar.GroupItem
│     └─ TextAlignRight
├─ Separator.Root
└─ div
   └─ Toolbar.Button
      ├─ Sparkle
      └─ span               name "Ask AI"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Separator.Root | `bits-ui` | _not audited_ |
| [Sparkle](../haruaki07-phosphor-svelte/s/phosphor-svelte-sparkle.md) | `phosphor-svelte/lib/Sparkle` | 58.8 |
| [TextAlignCenter](../haruaki07-phosphor-svelte/t/phosphor-svelte-textaligncenter.md) | `phosphor-svelte/lib/TextAlignCenter` | 58.8 |
| [TextAlignLeft](../haruaki07-phosphor-svelte/t/phosphor-svelte-textalignleft.md) | `phosphor-svelte/lib/TextAlignLeft` | 58.8 |
| [TextAlignRight](../haruaki07-phosphor-svelte/t/phosphor-svelte-textalignright.md) | `phosphor-svelte/lib/TextAlignRight` | 58.8 |
| [TextB](../haruaki07-phosphor-svelte/t/phosphor-svelte-textb.md) | `phosphor-svelte/lib/TextB` | 58.8 |
| [TextItalic](../haruaki07-phosphor-svelte/t/phosphor-svelte-textitalic.md) | `phosphor-svelte/lib/TextItalic` | 58.8 |
| [TextStrikethrough](../haruaki07-phosphor-svelte/t/phosphor-svelte-textstrikethrough.md) | `phosphor-svelte/lib/TextStrikethrough` | 58.8 |
| Toolbar.Button | `bits-ui` | _not audited_ |
| Toolbar.Group | `bits-ui` | _not audited_ |
| Toolbar.GroupItem | `bits-ui` | _not audited_ |
| Toolbar.Root | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ToolbarDemo
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ToolbarDemo: [0.93, 0.50] radius: 8, color: #1a7f37
    DataAttrsValueContentMobile: [0.82, 0.58]
    Toc: [0.76, 0.61]
    DialogTooltipTest: [0.66, 0.90]
    DialogDemoNested: [0.59, 0.52]
    CssVarsDetailsMobile: [0.50, 0.72]
    MeterDemoCustom +1 tied: [0.34, 0.47]
    ComboboxDemo +1 tied: [0.33, 0.40]
    TooltipDemoTether: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.10 | 1 | [DataAttrsValueContentMobile](docs-dataattrsvaluecontentmobile.md) |
| 0.11 | 1 | [Toc](docs-toc.md) |
| 0.11 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.12 | 1 | [DialogDemoNested](docs-dialogdemonested.md) |
| 0.12 | 1 | [CssVarsDetailsMobile](docs-cssvarsdetailsmobile.md) |
| 0.13 | 2 | [MeterDemoCustom](docs-meterdemocustom.md), [ProgressDemoCustom](docs-progressdemocustom.md) |
| 0.13 | 2 | [ComboboxDemo](docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) |
| 0.15 | 1 | [TooltipDemoTether](docs-tooltipdemotether.md) |
| 0.15 | 1 | [AccordionDemoCustomItem](docs-accordiondemocustomitem.md) |
| 0.15 | 1 | [PropsTypeContentMobile](docs-propstypecontentmobile.md) |
| 0.16 | 1 | [TooltipDemoGroup](docs-tooltipdemogroup.md) |
| 0.16 | 1 | [AccordionDemo](docs-accordiondemo.md) |
| 0.16 | 1 | [TooltipDemoDelayDuration](docs-tooltipdemodelayduration.md) |
| 0.16 | 3 | [RadioGroupDemo](docs-radiogroupdemo.md), [RadioGroupDemoDisabled](docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](docs-radiogroupdemoreadonly.md) |
| 0.16 | 1 | [LinkPreviewDemoTransition](docs-linkpreviewdemotransition.md) |
| 0.16 | 2 | [ContextMenuDemoTransition](docs-contextmenudemotransition.md), [TooltipDemo](docs-tooltipdemo.md) |
| 0.16 | 1 | [MeterDemo](docs-meterdemo.md) |
| 0.16 | 2 | [SliderDemo](docs-sliderdemo.md), [SliderDemoVertical](docs-sliderdemovertical.md) |
| 0.17 | 1 | [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md) |
| 0.17 | 1 | [AvatarDemo](docs-avatardemo.md) |
| 0.17 | 1 | [LightSwitch](docs-lightswitch.md) |
| 0.17 | 1 | [ScrollAreaDemo](docs-scrollareademo.md) |
| 0.17 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.18 | 1 | [ProgressDemo](docs-progressdemo.md) |
| 0.18 | 1 | [InputOTPSlot](../leboncoin-spark-ios/sparkcomponentinputotp-inputotpslot.md) |
| 0.18 | 1 | [PopoverDemoHover](docs-popoverdemohover.md) |
| 0.18 | 2 | [DataAttrsValueContent](docs-dataattrsvaluecontent.md), [PropsTypeContent](docs-propstypecontent.md) |
| 0.18 | 1 | [TooltipDemoSkipDelay](docs-tooltipdemoskipdelay.md) |
| 0.19 | 2 | [SwitchOff](docs-switchoff.md), [SwitchOn](docs-switchon.md) |
| 0.19 | 1 | [ContextMenuDemoNested](docs-contextmenudemonested.md) |
| 0.19 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.19 | 1 | [CollapsibleDemoTransitions](docs-collapsibledemotransitions.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/toolbar-demo.svelte`
- Read on 2026-12-02
- Fingerprint `0ee7a515ab38`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
