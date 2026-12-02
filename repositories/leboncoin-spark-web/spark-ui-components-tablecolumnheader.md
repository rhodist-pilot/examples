---
component: leboncoin/spark-web#packages/components/src/table/internal/TableColumnHeader.tsx:TableColumnHeader
name: TableColumnHeader
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 56.68
dimensions:
  accessibility: 0.8929
  api-design: 0.4
  code-quality: 0.8053
  composition: 0.375
  dependencies: 0.6354
  documentation: 0.1429
  i18n: 0.5
  performance: 0.0861
  resilience: 0.7333
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 20
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - labels-from-page
  - peer-dependency-correctness
  - required-input-defaults
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-dependency-tree
  - state-coverage
  - style-overrides
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - huntabyte/bits-ui#docs/src/lib/components/doc-page-header.svelte:DocPageHeader
  - rhodist-pilot/primitives#apps/ssr-testing/app/portal/conditional-portal.tsx:ConditionalPortal
  - tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/component-examples/peek-a-boo.tsx:Home
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/css-vars/css-vars-details-mobile.svelte:CssVarsDetailsMobile
  - tailwindlabs/headlessui#playgrounds/vue/src/components/dialog/slide-over.vue:SlideOver
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 514f92349e80
---

# TableColumnHeader

[← all components](../../README.md) · 56.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TableColumnHeader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TableColumnHeader"]{0.893, 1.000, 0.400, 0.143, 0.000, 0.086, 0.805, 0.635, 0.500, 0.733, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 8 of 9 | 89% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 4 · 1 could not be checked | 9%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 81% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 73% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: column, state, resizeState, stickyHeader, resizeCallbacks, isLastColumnInRow. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the attributes the page passes on the element that carries the component's role, or accept aria-label, aria-labelledby and aria-describedby as inputs and set them there. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 220616 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: column, state, resizeState, stickyHeader, resizeCallbacks, isLastColumnInRow. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Compressed bundle size | Performance | 7% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 29283 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Missing required inputs | Resilience & Error Handling | 20% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'column', 'state', 'stickyHeader', 'resizeCallbacks', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Complexity | Code Quality | 50% | No function in the component is too complex to follow. | The most complex function scores 20 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/table/internal/TableColumnHeader.tsx:52` | `jsx-a11y/no-redundant-roles` | error | The `th` element has an implicit role of `columnheader`. Defining this explicitly is redundant and should be avoided. |
| `packages/components/src/table/internal/TableColumnHeader.tsx:84` | `jsx-a11y/no-redundant-roles` | error | The `th` element has an implicit role of `columnheader`. Defining this explicitly is redundant and should be avoided. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 4 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
th                     text from computed  ·  onKeyDown  ·  role="columnheader"
├─ div                 text from computed
│  ├─ button           onKeyDown
│  │  └─ span          text from prop
│  └─ span             when allowsSorting is true  ·  aria-hidden="true"
│     └─ Icon          text from prop
└─ TableColumnResizer  when resizeState is true and allowsResizing is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Icon](spark-ui-components-icon.md) | `../../icon` | 79.0 |
| [TableColumnResizer](spark-ui-components-tablecolumnresizer.md) | `./TableColumnResizer` | 55.8 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TableHeaderRowRenderer](spark-ui-components-tableheaderrowrenderer.md) | 50.6 |

## How it compares

```mermaid
quadrantChart
    title TableColumnHeader
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TableColumnHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    DocPageHeader: [0.82, 0.65]
    ConditionalPortal: [0.32, 0.73]
    Home · playground-react: [0.30, 0.58]
    CssVarsDetailsMobile: [0.24, 0.79]
    SlideOver: [0.21, 0.90]
    TooltipDemoControlledTriggerId: [0.20, 0.71]
    Home · playground-react +1 tied: [0.19, 0.61]
    MeterDemoCustom +1 tied: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [DocPageHeader](../huntabyte-bits-ui/docs-docpageheader.md) |
| 0.31 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.31 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.32 | 1 | [CssVarsDetailsMobile](../huntabyte-bits-ui/docs-cssvarsdetailsmobile.md) |
| 0.32 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.33 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.33 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.34 | 2 | [MeterDemoCustom](../huntabyte-bits-ui/docs-meterdemocustom.md), [ProgressDemoCustom](../huntabyte-bits-ui/docs-progressdemocustom.md) |
| 0.34 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.35 | 1 | [DataAttrsValueContentMobile](../huntabyte-bits-ui/docs-dataattrsvaluecontentmobile.md) |
| 0.35 | 1 | [Example · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.35 | 2 | [DataAttrsValueContent](../huntabyte-bits-ui/docs-dataattrsvaluecontent.md), [PropsTypeContent](../huntabyte-bits-ui/docs-propstypecontent.md) |
| 0.35 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.35 | 1 | [CollapsibleHiddenUntilFoundTest](../sveltejs-kit/tests-collapsiblehiddenuntilfoundtest.md) |
| 0.36 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.36 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.36 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.36 | 1 | [A11yProgress](spark-a11yprogress.md) |
| 0.36 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.36 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.36 | 1 | [PopoverDemo](../huntabyte-bits-ui/docs-popoverdemo.md) |
| 0.36 | 1 | [Toc](../huntabyte-bits-ui/docs-toc.md) |
| 0.36 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.36 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.36 | 1 | [TooltipDemoTether](../huntabyte-bits-ui/docs-tooltipdemotether.md) |
| 0.36 | 1 | [DialogDemo](../huntabyte-bits-ui/docs-dialogdemo.md) |
| 0.36 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multiple-elements-home.md) |
| 0.36 | 1 | [PopoverDemoOverlay](../huntabyte-bits-ui/docs-popoverdemooverlay.md) |
| 0.36 | 1 | [Example · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.36 | 1 | [A11yFileUpload](spark-a11yfileupload.md) |
| 0.36 | 1 | [PopoverDemoHover](../huntabyte-bits-ui/docs-popoverdemohover.md) |
| 0.36 | 1 | [PropsTable](../huntabyte-bits-ui/docs-propstable.md) |
| 0.36 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.37 | 1 | [DialogDemoNested](../huntabyte-bits-ui/docs-dialogdemonested.md) |
| 0.37 | 2 | [AlertDialogForceMountTest](../sveltejs-kit/tests-alertdialogforcemounttest.md), [DialogForceMountTest](../sveltejs-kit/tests-dialogforcemounttest.md) |
| 0.37 | 1 | [A11yPopover](spark-a11ypopover.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/table/internal/TableColumnHeader.tsx`
- Read on 2026-12-02
- Fingerprint `514f92349e80`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
