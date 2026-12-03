---
component: vercel/next.js#dist/esm/client/link.js:Link
name: Link
repository: vercel/next.js
origin: installed
owner: null
ownerSource: null
version: 16.2.11
score: 66.34
dimensions:
  accessibility: 1
  api-design: 0.5833
  code-quality: 0.6442
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.4524
  resilience: 0.8205
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - required-input-defaults
  - simple-functions
  - state-coverage
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design-icons#es/components/Icon.js:Icon
  - theKashey/react-remove-scroll#dist/es2019/UI.js:RemoveScroll
  - storybookjs/storybook#dist/components/index.js:Link2
  - ant-design/ant-design#components/flex/index.tsx:Flex
  - leboncoin/spark-web#packages/components/src/dialog/DialogCloseButton.tsx:Dialog.CloseButton
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 52a0a9ec6692
---

# Link

[← all components](../../README.md) · 66.3 · react · vercel/next.js

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Link
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Link"]{1.000, 1.000, 0.583, 0.000, 0.000, 0.452, 0.644, 1.000, 1.000, 0.821, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 58%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 45%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 64%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 82% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: href, as, children, prefetch, passHref, replace, shallow, scroll, locale, onClick, onNavigate, onMouseEnter, onTouchStart, legacyBehavior, transitionTypes. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 92 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: href, as, children, prefetch, passHref, replace, shallow, scroll, locale, onClick, onNavigate, onMouseEnter, onTouchStart, legacyBehavior, transitionTypes. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing required inputs | Resilience & Error Handling | 46% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'href', 'passHref', 'shallow', 'locale', 'onMouseEnter', 'onTouchStart', 'transitionTypes', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 53% | Raw bundle is 59500 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
a            text from prop
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Link
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Link: [0.93, 0.50] radius: 8, color: #1a7f37
    Icon: [0.82, 0.46]
    RemoveScroll: [0.79, 0.64]
    Link2: [0.52, 0.20]
    Flex: [0.51, 0.70]
    Dialog.CloseButton +1 tied: [0.41, 0.90]
    Dropdown.Popover: [0.19, 0.85]
    Filler: [0.14, 0.34]
    CircularMeter.Label: [0.08, 0.69]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.42 | 1 | [Icon](../ant-design-ant-design-icons/ant-design-icons-es-components-icon-icon.md) |
| 0.42 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.42 | 1 | [Link2](../storybookjs-storybook/storybook-link2.md) |
| 0.42 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.42 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.43 | 1 | [Dropdown.Popover](../leboncoin-spark-web/spark-ui-components-dropdown-popover.md) |
| 0.43 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.43 | 1 | [CircularMeter.Label](../leboncoin-spark-web/spark-ui-components-circularmeter-label.md) |
| 0.43 | 2 | [Meter.Label](../leboncoin-spark-web/spark-ui-components-meter-label.md), [Progress.Label](../leboncoin-spark-web/spark-ui-components-progress-label.md) |
| 0.43 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.43 | 1 | [CommandLinkItem](../huntabyte-bits-ui/bits-ui-commandlinkitem.md) |
| 0.43 | 1 | [MenuSubTrigger](../huntabyte-bits-ui/bits-ui-menusubtrigger.md) |
| 0.44 | 1 | [SliderThumb](../mui-base-ui/base-ui-react-sliderthumb.md) |
| 0.44 | 1 | [Switch](../leboncoin-spark-web/spark-ui-components-switch.md) |
| 0.44 | 1 | [NavigationMenuLink](../huntabyte-bits-ui/bits-ui-navigationmenulink.md) |
| 0.44 | 1 | [LinkPreviewTrigger](../huntabyte-bits-ui/bits-ui-linkpreviewtrigger.md) |
| 0.44 | 1 | [StickyScrollBar](../react-component-table/rc-component-table-stickyscrollbar.md) |
| 0.44 | 1 | [ContextMenuTrigger](../huntabyte-bits-ui/bits-ui-contextmenutrigger.md) |
| 0.44 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |
| 0.44 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.44 | 1 | [Form](../mui-base-ui/base-ui-react-form.md) |
| 0.44 | 2 | [Stepper.DecrementButton](../leboncoin-spark-web/spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](../leboncoin-spark-web/spark-ui-components-stepper-incrementbutton.md) |
| 0.44 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |
| 0.44 | 1 | [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) |
| 0.44 | 1 | [MenuRadioItem](../huntabyte-bits-ui/bits-ui-menuradioitem.md) |
| 0.44 | 1 | [Slider.Thumb](../leboncoin-spark-web/spark-ui-components-slider-thumb.md) |
| 0.44 | 1 | [Tooltip · @rc-component/tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.44 | 1 | [ScrollArea](../huntabyte-bits-ui/bits-ui-scrollarea.md) |
| 0.44 | 1 | [Tooltip · storybook](../storybookjs-storybook/storybook-tooltip.md) |
| 0.44 | 3 | [MenuItem](../huntabyte-bits-ui/bits-ui-menuitem.md), [Meter](../huntabyte-bits-ui/bits-ui-meter.md), [Progress](../huntabyte-bits-ui/bits-ui-progress.md) |
| 0.44 | 1 | [RefSelectTrigger](../react-component-select/rc-component-select-refselecttrigger.md) |
| 0.44 | 1 | [SelectItem](../huntabyte-bits-ui/bits-ui-selectitem.md) |
| 0.45 | 2 | [RatingGroupItem](../huntabyte-bits-ui/bits-ui-ratinggroupitem.md), [TabsContent](../huntabyte-bits-ui/bits-ui-tabscontent.md) |
| 0.45 | 1 | [AccordionContent](../huntabyte-bits-ui/bits-ui-accordioncontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Other versions in this audit

This page describes version 16.2.11 (installed). The organization also uses these versions of the same component. Each is scored separately and not compared with this one, because they are the same component at different points in time.

| Version | Where | Score |
| :--- | :--- | ---: |
| 16.2.2 | installed from vercel/next.js | 62.0 |

## Where these numbers came from

- Source: `dist/esm/client/link.js`
- Read on 2026-12-02
- Fingerprint `52a0a9ec6692`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
