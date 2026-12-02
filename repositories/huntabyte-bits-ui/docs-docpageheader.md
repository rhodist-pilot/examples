---
component: huntabyte/bits-ui#docs/src/lib/components/doc-page-header.svelte:DocPageHeader
name: DocPageHeader
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 60.66
dimensions:
  accessibility: 1
  api-design: 0.75
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.7935
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - error-containment
  - import-hygiene
  - input-documentation
  - light-dependencies
  - loading-state-handling
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/css-vars/css-vars-details-mobile.svelte:CssVarsDetailsMobile
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-controlled-trigger-id.svelte:TooltipDemoControlledTriggerId
  - leboncoin/spark-web#packages/components/src/table/internal/TableColumnHeader.tsx:TableColumnHeader
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/data-attrs/data-attrs-value-content-mobile.svelte:DataAttrsValueContentMobile
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-scroll-container-test.svelte:TooltipScrollContainerTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 81c3cc2d7a25
---

# DocPageHeader

[← all components](../../README.md) · 60.7 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DocPageHeader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["DocPageHeader"]{1.000, 1.000, 0.750, 0.000, 0.000, 0.793, 0.938, 1.000, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 6 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 2 could not be checked | 79% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: metadata. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 3 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Dependency weight | Performance | 59% | The component delivers little code from outside its own repository. | The component delivers 70.4 KB of code from outside its repository, most of it from runed, phosphor-svelte, esm-env. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

12 elements, nested 4 deep: 1 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
PageHeader
├─ PageHeaderHeading        text from computed
│  └─ span                  name "Documentation"  ·  aria-hidden="true"
├─ PageHeaderDescription    text from computed
├─ span                     name "This is a documentation section that potentiall…"  ·  when metadata.llms is true  ·  aria-hidden="true"
├─ div                      when metadata.llms is true
│  ├─ button                name "Copy Page"  ·  onfocus
│  │  ├─ Copy               when copyState is false or copyState.isCopied is false
│  │  └─ Check              when copyState is true and copyState.isCopied is true
│  └─ CopyPageDropdown
└─ div
   └─ SidebarSponsorMobile
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **span** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Check | `phosphor-svelte/lib/Check` | _not audited_ |
| Copy | `phosphor-svelte/lib/Copy` | _not audited_ |
| [CopyPageDropdown](docs-copypagedropdown.md) | `./copy-page-dropdown.svelte` | 61.4 |
| [PageHeader](docs-pageheader.md) | `./page-header/page-header.svelte` | 52.5 |
| [PageHeaderDescription](docs-pageheaderdescription.md) | `./page-header/page-header-description.svelte` | 52.5 |
| [PageHeaderHeading](docs-pageheaderheading.md) | `./page-header/page-header-heading.svelte` | 52.5 |
| [SidebarSponsorMobile](docs-sidebarsponsormobile.md) | `./sidebar-sponsor-mobile.svelte` | 59.9 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [DocPage](docs-docpage.md) | 60.1 |

## How it compares

```mermaid
quadrantChart
    title DocPageHeader
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DocPageHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    CssVarsDetailsMobile: [0.82, 0.62]
    TooltipDemoControlledTriggerId: [0.54, 0.55]
    TableColumnHeader: [0.48, 0.37]
    DataAttrsValueContentMobile: [0.21, 0.48]
    TooltipScrollContainerTest: [0.21, 0.90]
    DialogTooltipTest: [0.12, 0.80]
    DataAttrsValueContent +1 tied: [0.11, 0.64]
    PropsTable: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [CssVarsDetailsMobile](docs-cssvarsdetailsmobile.md) |
| 0.26 | 1 | [TooltipDemoControlledTriggerId](docs-tooltipdemocontrolledtriggerid.md) |
| 0.26 | 1 | [TableColumnHeader](../leboncoin-spark-web/spark-ui-components-tablecolumnheader.md) |
| 0.27 | 1 | [DataAttrsValueContentMobile](docs-dataattrsvaluecontentmobile.md) |
| 0.27 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.28 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.28 | 2 | [DataAttrsValueContent](docs-dataattrsvaluecontent.md), [PropsTypeContent](docs-propstypecontent.md) |
| 0.28 | 1 | [PropsTable](docs-propstable.md) |
| 0.29 | 1 | [DialogDemoNested](docs-dialogdemonested.md) |
| 0.29 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.29 | 1 | [TooltipDemoTether](docs-tooltipdemotether.md) |
| 0.29 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.30 | 1 | [Toc](docs-toc.md) |
| 0.30 | 1 | [DialogDemo](docs-dialogdemo.md) |
| 0.30 | 1 | [ToolbarDemo](docs-toolbardemo.md) |
| 0.30 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.30 | 2 | [MeterDemoCustom](docs-meterdemocustom.md), [ProgressDemoCustom](docs-progressdemocustom.md) |
| 0.30 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.30 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.30 | 1 | [PropsTypeContentMobile](docs-propstypecontentmobile.md) |
| 0.30 | 1 | [PopoverDemoHover](docs-popoverdemohover.md) |
| 0.31 | 1 | [DialogShadowRootTest](../sveltejs-kit/tests-dialogshadowroottest.md) |
| 0.31 | 1 | [PopoverDemo](docs-popoverdemo.md) |
| 0.31 | 1 | [PopoverDemoOverlay](docs-popoverdemooverlay.md) |
| 0.31 | 1 | [PropCopy](docs-propcopy.md) |
| 0.31 | 1 | [AccordionDemoCustomItem](docs-accordiondemocustomitem.md) |
| 0.31 | 1 | [InputOTP.Slot](../leboncoin-spark-web/spark-ui-components-inputotp-slot.md) |
| 0.31 | 1 | [CollapsibleHiddenUntilFoundTest](../sveltejs-kit/tests-collapsiblehiddenuntilfoundtest.md) |
| 0.32 | 1 | [MeterDemo](docs-meterdemo.md) |
| 0.32 | 1 | [AccordionDemo](docs-accordiondemo.md) |
| 0.32 | 1 | [DateRangePickerDemo](docs-daterangepickerdemo.md) |
| 0.32 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.32 | 1 | [TooltipTriggerTeardownTest](../sveltejs-kit/tests-tooltiptriggerteardowntest.md) |
| 0.32 | 1 | [TooltipDemoDelayDuration](docs-tooltipdemodelayduration.md) |
| 0.32 | 1 | [ThemeSwitcher](docs-themeswitcher.md) |
| 0.32 | 2 | [AvatarDemoLinkPreview](docs-avatardemolinkpreview.md), [LinkPreviewDemo](docs-linkpreviewdemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/doc-page-header.svelte`
- Read on 2026-12-02
- Fingerprint `81c3cc2d7a25`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
