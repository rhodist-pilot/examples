---
component: NG-ZORRO/ng-zorro-antd#components/image/image-preview.component.ts:NzImagePreview
name: NzImagePreview
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@stygian-desolator"
ownerSource: codeowners
version: 22.2.1
score: 65.64
dimensions:
  accessibility: 0.7506
  api-design: 1
  code-quality: 0.8831
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.5952
  resilience: 0
  security: 1
  testing: 0.5385
  token-compliance: 1
  versioning: 1
findings: 20
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - focus-management
  - import-hygiene
  - keyboard-operability
  - loading-state-handling
  - pluralization
  - semantic-elements
  - ssr-compatibility
  - state-coverage
  - translatable-text
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - codesandbox/sandpack#dist/index.mjs:SandpackConsole
  - codesandbox/sandpack#dist/unstyled/index.mjs:SandpackConsole
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/app.component.ts:App
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/header/github-button.component.ts:GithubButton
  - tailwindlabs/headlessui#playgrounds/vue/src/components/dialog/slide-over.vue:SlideOver
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 7cb74cea3ada
---

# NzImagePreview

[← all components](../../README.md) · 65.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@stygian-desolator](https://github.com/stygian-desolator) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzImagePreview
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzImagePreview"]{0.751, 1.000, 1.000, 0.000, 0.538, 0.595, 0.883, 1.000, 0.000, 0.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 9 | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 88% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Semantic elements | Accessibility | 20% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Focus management | Accessibility | 33% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 8 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 35% | The component delivers 187.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

19 elements, nested 7 deep: 4 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-image-preview
├─ div
├─ div
│  ├─ div              when images.length is greater than 1
│  │  └─ nz-icon
│  ├─ div              when images.length is greater than 1
│  │  └─ nz-icon
│  └─ ul
│     ├─ li            name "/"  ·  when images.length is greater than 1
│     └─ li
│        └─ nz-icon
└─ div
   └─ div              role="dialog"  ·  aria-modal="true"
      ├─ div           aria-hidden="true"
      ├─ div
      │  └─ div
      │     └─ div
      │        └─ img  when $index is index
      └─ div           aria-hidden="true"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-image-preview** — Rhodist could not tell what kind of element \<nz-image-preview> is.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (i) **li** — Text written directly into the component, not through translation.
- (!) **li** — Interactive, with no accessible name.
- (!) **li** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzImagePreview
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzImagePreview: [0.93, 0.50] radius: 8, color: #1a7f37
    SandpackConsole · codesandbox/sandpack-react +1 tied: [0.82, 0.10]
    App: [0.71, 0.27]
    GithubButton: [0.62, 0.57]
    SlideOver: [0.46, 0.44]
    SandpackPreview · codesandbox/sandpack-react +1 tied: [0.39, 0.25]
    FixedWidgets: [0.23, 0.68]
    NzTimeline: [0.19, 0.53]
    ContributorsList: [0.08, 0.46]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.40 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.41 | 1 | [App](ng-zorro-antd-app.md) |
| 0.41 | 1 | [GithubButton](ng-zorro-antd-githubbutton.md) |
| 0.41 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.41 | 2 | [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md), [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackpreview.md) |
| 0.42 | 1 | [FixedWidgets](ng-zorro-antd-fixedwidgets.md) |
| 0.42 | 1 | [NzTimeline](ng-zorro-antd-nztimeline.md) |
| 0.42 | 1 | [ContributorsList](ng-zorro-antd-contributorslist.md) |
| 0.43 | 1 | [Popover · playground-vue](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.43 | 1 | [Radio](../ant-design-ant-design/antd-radio.md) |
| 0.43 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.43 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.43 | 1 | [NzComment](ng-zorro-antd-nzcomment.md) |
| 0.44 | 1 | [NzSkeleton](ng-zorro-antd-nzskeleton.md) |
| 0.44 | 1 | [NzEmpty](ng-zorro-antd-nzempty.md) |
| 0.44 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.44 | 1 | [A11yInput](../leboncoin-spark-web/spark-a11yinput.md) |
| 0.44 | 1 | [NzPopconfirm](ng-zorro-antd-nzpopconfirm.md) |
| 0.44 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.44 | 1 | [A11yTextarea](../leboncoin-spark-web/spark-a11ytextarea.md) |
| 0.44 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.44 | 1 | [Popover · @spark-ui/components](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.45 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.45 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.45 | 1 | [NzTreeView](ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.45 | 5 | [DateHeader](ng-zorro-antd-dateheader.md), [DecadeHeader](ng-zorro-antd-decadeheader.md), [MonthHeader](ng-zorro-antd-monthheader.md), [QuarterHeader](ng-zorro-antd-quarterheader.md), [YearHeader](ng-zorro-antd-yearheader.md) |
| 0.45 | 1 | [A11yReport](../leboncoin-spark-web/spark-a11yreport.md) |
| 0.45 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |
| 0.45 | 1 | [Home](../tailwindlabs-headlessui/playground-vue-home.md) |
| 0.45 | 1 | [PasswordToggleField](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.45 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.45 | 1 | [Popover · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-popover.md) |
| 0.45 | 1 | [Menubar](../radix-ui-primitives/radix-ui-react-menubar-menubar.md) |
| 0.45 | 1 | [OneSlidePerMove](../leboncoin-spark-web/spark-oneslidepermove.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/image/image-preview.component.ts`
- Read on 2026-12-02
- Fingerprint `7cb74cea3ada`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
