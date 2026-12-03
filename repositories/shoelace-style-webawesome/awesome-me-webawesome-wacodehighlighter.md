---
component: shoelace-style/webawesome#packages/webawesome/src/components/code-highlighter/code-highlighter.ts:WaCodeHighlighter
name: WaCodeHighlighter
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 73.78
dimensions:
  accessibility: 0.75
  api-design: 0.8333
  code-quality: 0.9167
  composition: 1
  dependencies: 0.5
  documentation: 0.5
  i18n: null
  performance: 0.1667
  resilience: 0.5
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - loading-state-handling
  - no-known-vulnerabilities
  - semantic-elements
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/tree-view/checkbox.ts:NzTreeNodeCheckbox
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/nav-bottom/nav-bottom.component.ts:NavBottom
  - NG-ZORRO/ng-zorro-antd#components/tree-view/option.ts:NzTreeNodeOption
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-node-checkbox.component.ts:NzTreeNodeBuiltinCheckbox
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/filter-trigger.component.ts:NzFilterTrigger
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: b9121764fb5f
---

# WaCodeHighlighter

[← all components](../../README.md) · 73.8 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaCodeHighlighter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["WaCodeHighlighter"]{0.750, 1.000, 0.833, 0.500, 0.700, 0.167, 0.917, 0.500, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 2 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 50% | Every input declares its type. | Add types to every public input. Untyped: code, label, language. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 207994 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 41670 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Dependency weight | Performance | 40% | The component delivers 150.5 KB of code from outside its repository, most of it from microlighter, @floating-ui/core, @floating-ui/dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
pre             onKeydown  ·  role="region"  ·  aria-label="(dynamic)"
└─ code
wa-copy-button  when withoutCopy is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **wa-copy-button** — Rhodist could not tell what kind of element \<wa-copy-button> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaCodeHighlighter
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaCodeHighlighter: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTreeNodeCheckbox: [0.82, 0.51]
    NavBottom: [0.37, 0.34]
    NzTreeNodeOption: [0.34, 0.54]
    NzTreeNodeBuiltinCheckbox: [0.33, 0.36]
    NzFilterTrigger: [0.13, 0.29]
    RovingFocusGroupItem: [0.09, 0.10]
    NavigationMenuTrigger: [0.09, 0.36]
    Tab: [0.08, 0.28]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [NzTreeNodeCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodecheckbox.md) |
| 0.39 | 1 | [NavBottom](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navbottom.md) |
| 0.40 | 1 | [NzTreeNodeOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodeoption.md) |
| 0.40 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.41 | 1 | [NzFilterTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfiltertrigger.md) |
| 0.41 | 1 | [RovingFocusGroupItem](../radix-ui-primitives/radix-ui-react-roving-focus-rovingfocusgroupitem.md) |
| 0.41 | 1 | [NavigationMenuTrigger](../mui-base-ui/base-ui-react-navigationmenutrigger.md) |
| 0.41 | 1 | [Tab](../tusen-ai-naive-ui/naive-ui-tab.md) |
| 0.42 | 1 | [SortButton](../tusen-ai-naive-ui/naive-ui-sortbutton.md) |
| 0.42 | 1 | [Cell](../tusen-ai-naive-ui/naive-ui-cell.md) |
| 0.42 | 1 | [A11yRatingDisplay](../leboncoin-spark-web/spark-a11yratingdisplay.md) |
| 0.42 | 1 | [NzMenuItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenuitem.md) |
| 0.42 | 1 | [NzFormLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformlabel.md) |
| 0.42 | 1 | [Card](../tusen-ai-naive-ui/naive-ui-card.md) |
| 0.42 | 1 | [A11yToast](../leboncoin-spark-web/spark-a11ytoast.md) |
| 0.42 | 1 | [A11yDivider](../leboncoin-spark-web/spark-a11ydivider.md) |
| 0.42 | 1 | [A11yChip](../leboncoin-spark-web/spark-a11ychip.md) |
| 0.42 | 1 | [NzTabBody](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabbody.md) |
| 0.42 | 1 | [Body](../tusen-ai-naive-ui/naive-ui-body.md) |
| 0.42 | 1 | [AccordionContent](../radix-ui-primitives/radix-ui-react-accordion-accordioncontent.md) |
| 0.43 | 1 | [WaScroller](awesome-me-webawesome-wascroller.md) |
| 0.43 | 1 | [A11ySwitch](../leboncoin-spark-web/spark-a11yswitch.md) |
| 0.43 | 1 | [NzBreadCrumbItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbitem.md) |
| 0.43 | 1 | [A11yProgress](../leboncoin-spark-web/spark-a11yprogress.md) |
| 0.43 | 1 | [A11yStepper](../leboncoin-spark-web/spark-a11ystepper.md) |
| 0.43 | 1 | [A11yTextLink](../leboncoin-spark-web/spark-a11ytextlink.md) |
| 0.43 | 1 | [TransferList](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlist-transferlist.md) |
| 0.43 | 1 | [PageHeader](../huntabyte-bits-ui/docs-pageheader.md) |
| 0.43 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.43 | 1 | [Marquee](../tusen-ai-naive-ui/naive-ui-marquee.md) |
| 0.43 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |
| 0.43 | 1 | [NzStatisticContentValue](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.43 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.43 | 2 | [SandpackCodeViewer · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeviewer.md), [SandpackCodeViewer · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeviewer.md) |
| 0.43 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.43 | 1 | [A11yKbd](../leboncoin-spark-web/spark-a11ykbd.md) |
| 0.43 | 1 | [NzCheckboxGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcheckboxgroup.md) |
| 0.43 | 1 | [CascaderOption](../tusen-ai-naive-ui/naive-ui-cascaderoption.md) |
| 0.43 | 1 | [CollapseTransition](../tusen-ai-naive-ui/naive-ui-collapsetransition.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/code-highlighter/code-highlighter.ts`
- Read on 2026-12-02
- Fingerprint `b9121764fb5f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
