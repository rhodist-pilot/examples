---
component: huntabyte/bits-ui#docs/src/lib/components/demos/popover-demo-overlay.svelte:PopoverDemoOverlay
name: PopoverDemoOverlay
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 58.36
dimensions:
  accessibility: 0.7895
  api-design: 0.5
  code-quality: 0.9375
  composition: 0.3
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9698
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - form-field-name
  - form-integration
  - import-hygiene
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/popover-demo.svelte:PopoverDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/avatar-demo-link-preview.svelte:AvatarDemoLinkPreview
  - huntabyte/bits-ui#docs/src/lib/components/demos/link-preview-demo.svelte:LinkPreviewDemo
  - tailwindlabs/headlessui#playgrounds/react/page-examples/dialog/dialog-built-in-transition.tsx:Home
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-controlled-trigger-id.svelte:TooltipDemoControlledTriggerId
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 678d8f76a207
---

# PopoverDemoOverlay

[← all components](../../README.md) · 58.4 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PopoverDemoOverlay
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["PopoverDemoOverlay"]{0.789, 1.000, 0.500, 0.000, 0.000, 0.970, 0.938, 1.000, 0.000, 0.300, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 79%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 97% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 4 | 30%, below threshold |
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
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 7 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

24 elements, nested 7 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Popover.Root
├─ Popover.Trigger                        "Resize"
└─ Popover.Portal
   ├─ Popover.Overlay
   └─ Popover.Content
      ├─ div
      │  ├─ div
      │  │  └─ ImageSquare
      │  └─ div
      │     ├─ h4                         name "Resize image"
      │     └─ p                          name "Resize your photos easily"
      ├─ Separator.Root
      └─ div
         ├─ div
         │  ├─ div
         │  │  ├─ span                    name "Width"
         │  │  ├─ span                    name "W"  ·  aria-hidden="true"
         │  │  └─ input
         │  └─ div
         │     ├─ span                    name "Height"
         │     ├─ span                    name "H"  ·  aria-hidden="true"
         │     └─ input
         └─ Toggle.Root
            └─ LinkSimpleHorizontalBreak
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Popover.Trigger** — Text written directly into the component, not through translation.
- (i) **h4** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (!) **input** — Interactive, with no accessible name.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (!) **input** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ImageSquare](../haruaki07-phosphor-svelte/i/phosphor-svelte-imagesquare.md) | `phosphor-svelte/lib/ImageSquare` | 58.8 |
| [LinkSimpleHorizontalBreak](../haruaki07-phosphor-svelte/l/phosphor-svelte-linksimplehorizontalbreak.md) | `phosphor-svelte/lib/LinkSimpleHorizontalBreak` | 58.8 |
| [Popover.Content](../leboncoin-spark-web/spark-ui-components-popover-content.md) | `bits-ui` | 79.6 |
| Popover.Overlay | `bits-ui` | _not audited_ |
| [Popover.Portal](../leboncoin-spark-web/spark-ui-components-popover-portal.md) | `bits-ui` | 73.2 |
| Popover.Root | `bits-ui` | _not audited_ |
| [Popover.Trigger](../leboncoin-spark-web/spark-ui-components-popover-trigger.md) | `bits-ui` | 77.3 |
| Separator.Root | `bits-ui` | _not audited_ |
| Toggle.Root | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title PopoverDemoOverlay
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PopoverDemoOverlay: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverDemo: [0.82, 0.50]
    AvatarDemoLinkPreview +1 tied: [0.16, 0.45]
    Home · playground-react: [0.15, 0.10]
    TooltipDemoControlledTriggerId: [0.13, 0.73]
    AppearExample: [0.10, 0.10]
    DialogDemo: [0.09, 0.52]
    CssVarsDetailsMobile: [0.08, 0.86]
    A11yPopover: [0.08, 0.30]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.01 | 1 | [PopoverDemo](docs-popoverdemo.md) |
| 0.25 | 2 | [AvatarDemoLinkPreview](docs-avatardemolinkpreview.md), [LinkPreviewDemo](docs-linkpreviewdemo.md) |
| 0.25 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.26 | 1 | [TooltipDemoControlledTriggerId](docs-tooltipdemocontrolledtriggerid.md) |
| 0.27 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.28 | 1 | [DialogDemo](docs-dialogdemo.md) |
| 0.28 | 1 | [CssVarsDetailsMobile](docs-cssvarsdetailsmobile.md) |
| 0.28 | 1 | [A11yPopover](../leboncoin-spark-web/spark-a11ypopover.md) |
| 0.28 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.29 | 1 | [CollapsibleHiddenUntilFoundDemo](docs-collapsiblehiddenuntilfounddemo.md) |
| 0.29 | 1 | [A11yDrawer](../leboncoin-spark-web/spark-a11ydrawer.md) |
| 0.29 | 1 | [PopoverDemoHover](docs-popoverdemohover.md) |
| 0.29 | 1 | [TooltipDemoTether](docs-tooltipdemotether.md) |
| 0.30 | 1 | [DropdownWithinDialog](../leboncoin-spark-web/spark-dropdownwithindialog.md) |
| 0.30 | 1 | [DocsPager](docs-docspager.md) |
| 0.30 | 1 | [TabsDemo](docs-tabsdemo.md) |
| 0.30 | 1 | [DataAttrsValueContentMobile](docs-dataattrsvaluecontentmobile.md) |
| 0.30 | 1 | [SeparatorDemo](docs-separatordemo.md) |
| 0.31 | 1 | [AccordionDemoCheckoutSteps](docs-accordiondemocheckoutsteps.md) |
| 0.31 | 1 | [DialogDemoNested](docs-dialogdemonested.md) |
| 0.31 | 1 | [PropsTable](docs-propstable.md) |
| 0.31 | 1 | [DocPageHeader](docs-docpageheader.md) |
| 0.31 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.31 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-dialog-home.md) |
| 0.31 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.32 | 1 | [CollapsibleDemo](docs-collapsibledemo.md) |
| 0.32 | 2 | [DataAttrsValueContent](docs-dataattrsvaluecontent.md), [PropsTypeContent](docs-propstypecontent.md) |
| 0.32 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.32 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.32 | 1 | [A11yAccordion](../leboncoin-spark-web/spark-a11yaccordion.md) |
| 0.32 | 1 | [PropsTypeContentMobile](docs-propstypecontentmobile.md) |
| 0.32 | 1 | [A11yCollapsible](../leboncoin-spark-web/spark-a11ycollapsible.md) |
| 0.33 | 1 | [ContextMenuDemo](docs-contextmenudemo.md) |
| 0.33 | 1 | [DropdownMenuDemo](docs-dropdownmenudemo.md) |
| 0.33 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.33 | 1 | [ComboboxWithinDialog](../leboncoin-spark-web/spark-comboboxwithindialog.md) |
| 0.33 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-page-page.md) |
| 0.33 | 1 | [ToolbarDemo](docs-toolbardemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/popover-demo-overlay.svelte`
- Read on 2026-12-02
- Fingerprint `678d8f76a207`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
