---
component: mui/base-ui#toast/viewport/ToastViewport.mjs:ToastViewport
name: ToastViewport
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 62.73
dimensions:
  accessibility: 0.8
  api-design: 0.6
  code-quality: 0.6667
  composition: 1
  dependencies: 1
  documentation: 0.2143
  i18n: 0.8
  performance: 0.8572
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - pluralization
  - required-input-defaults
  - semantic-elements
  - simple-functions
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - react-component/steps#es/StepIcon.js:StepIcon
  - mui/base-ui#tabs/indicator/TabsIndicator.mjs:TabsIndicator
  - react-component/collapse#es/PanelContent.js:PanelContent
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeterContent.tsx:CircularMeter.Content
  - ant-design/ant-design#components/splitter/Panel.tsx:InternalPanel
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 1b158fad7478
---

# ToastViewport

[← all components](../../README.md) · 62.7 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title ToastViewport
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ToastViewport"]{0.800, 1.000, 0.600, 0.214, 0.000, 0.857, 0.667, 1.000, 0.800, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 5 · 1 could not be checked | 80% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 4 of 6 | 67%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, style, children. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'render', 'className', 'style', 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 33 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: render, className, style, children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `toast/viewport/ToastViewport.mjs:25` | `no-unused-vars` | error | Variable 'render' is declared but never used. Unused variables should start with a '_'. |
| `toast/viewport/ToastViewport.mjs:26` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `toast/viewport/ToastViewport.mjs:27` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
└─ div        text from i18n  ·  when focused is false and highPriorityToasts has items
   └─ div     for each item  ·  role="alert"  ·  aria-atomic="true"
      ├─ div  text from prop
      └─ div  text from prop
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ToastViewport
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ToastViewport: [0.93, 0.50] radius: 8, color: #1a7f37
    StepIcon: [0.82, 0.54]
    TabsIndicator: [0.57, 0.72]
    PanelContent: [0.49, 0.32]
    CircularMeter.Content: [0.42, 0.86]
    InternalPanel: [0.39, 0.90]
    ForwardBubbleList: [0.21, 0.42]
    Toaster: [0.11, 0.47]
    FloatingPortalLite: [0.08, 0.48]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.26 | 1 | [TabsIndicator](base-ui-react-tabsindicator.md) |
| 0.27 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.27 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.27 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.28 | 1 | [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) |
| 0.29 | 1 | [Toaster](../timolins-react-hot-toast/react-hot-toast-toaster.md) |
| 0.29 | 1 | [FloatingPortalLite](base-ui-react-floatingportallite.md) |
| 0.29 | 1 | [DropdownMenuScrollPaddingTest](../sveltejs-kit/tests-dropdownmenuscrollpaddingtest.md) |
| 0.29 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.29 | 1 | [ComboboxInput](base-ui-react-comboboxinput.md) |
| 0.29 | 1 | [Loader](../wobsoriano-svelte-sonner/svelte-sonner-loader.md) |
| 0.29 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.30 | 1 | [DrawerViewport](base-ui-react-drawerviewport.md) |
| 0.30 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.30 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.30 | 1 | [Avatar.Placeholder](../leboncoin-spark-web/spark-ui-components-avatar-placeholder.md) |
| 0.30 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.30 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.30 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.30 | 1 | [NzMessageContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) |
| 0.30 | 1 | [ResponseBodyLine](../react-component-table/rc-component-table-responsebodyline.md) |
| 0.31 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.31 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.31 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.31 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.31 | 2 | [Table · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-markdown-table-table.md), [Table · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-table-table-table.md) |
| 0.31 | 1 | [SelectPopup](base-ui-react-selectpopup.md) |
| 0.31 | 1 | [ContextMenuRapidTest](../sveltejs-kit/tests-contextmenurapidtest.md) |
| 0.31 | 1 | [Switch](../leboncoin-spark-web/spark-ui-components-switch.md) |
| 0.31 | 1 | [Combobox.SelectedItems](../leboncoin-spark-web/spark-ui-components-combobox-selecteditems.md) |
| 0.31 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.31 | 1 | [Disclosure](../tailwindlabs-headlessui/playground-vue-disclosure.md) |
| 0.31 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.31 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `toast/viewport/ToastViewport.mjs`
- Read on 2026-12-02
- Fingerprint `1b158fad7478`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
