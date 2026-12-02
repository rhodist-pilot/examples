---
component: NG-ZORRO/ng-zorro-antd#components/hash-code/hash-code.component.ts:NzHashCode
name: NzHashCode
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@OriginRing"
ownerSource: codeowners
version: 22.2.1
score: 67.65
dimensions:
  accessibility: 0.3333
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0.6
  performance: 0.8086
  resilience: 0.5
  security: 1
  testing: 0.5385
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - pluralization
  - semantic-elements
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/check-list/check-list.component.ts:NzCheckList
  - ant-design/ant-design#components/layout/layout.tsx:Layout
  - NG-ZORRO/ng-zorro-antd#components/qr-code/qrcode.component.ts:NzQRCode
  - ant-design/antd-token-previewer#es/ThemeEditor.js:ThemeEditor
  - NG-ZORRO/ng-zorro-antd#components/breadcrumb/breadcrumb.component.ts:NzBreadCrumb
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1456ace87e65
---

# NzHashCode

[← all components](../../README.md) · 67.7 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@OriginRing](https://github.com/OriginRing) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzHashCode
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzHashCode"]{0.333, 1.000, 1.000, 0.000, 0.538, 0.809, 0.938, 1.000, 0.600, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 81% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 60% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzValue, nzTitle, nzLogo, nzMode, nzType, onNzOnCopy. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

58 elements, nested 8 deep: 2 interactive, 13 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-hash-code
├─ div                              when nzMode is not 'single' and nzMode is not 'rect'
│  ├─ div                           text from prop
│  ├─ div
│  │  └─ nz-icon
│  └─ div
├─ div                              when nzMode is 'single' or nzMode is 'rect'
│  └─ nz-icon
└─ div
   ├─ div
   │  ├─ div                        text from prop  ·  when hashDataList.length is greater than 8
   │  ├─ div                        name "····"  ·  when hashDataList.length is greater than 8
   │  ├─ div                        text from prop  ·  when hashDataList.length is greater than 8
   │  ├─ div                        text from prop  ·  when hashDataList.length is at most 8
   │  ├─ div                        text from prop  ·  when nzMode is 'single'
   │  ├─ div                        name "····"  ·  when nzMode is 'single'
   │  ├─ div                        text from prop  ·  when nzMode is 'single'
   │  ├─ div                        text from prop  ·  when hashDataList.length is greater than 16
   │  ├─ div                        name "····"  ·  when hashDataList.length is greater than 16
   │  ├─ div                        text from prop  ·  when hashDataList.length is greater than 16
   │  └─ div                        text from prop  ·  when hashDataList.length is at most 16
   └─ div
      └─ :svg:svg
         ├─ :svg:defs
         │  └─ :svg:linearGradient
         │     ├─ :svg:stop
         │     ├─ :svg:stop
         │     └─ :svg:stop
         └─ :svg:g
            └─ :svg:g
               ├─ :svg:g
               │  ├─ :svg:path
               │  ├─ :svg:path
               │  ├─ :svg:path
               │  ├─ :svg:path
               │  ├─ :svg:path
               │  └─ :svg:path
               ├─ :svg:g
               │  ├─ :svg:path
               │  ├─ :svg:path
               │  ├─ :svg:path
               │  ├─ :svg:path
               │  ├─ :svg:path
               │  └─ :svg:path
               ├─ :svg:g
               │  ├─ :svg:path
               │  ├─ :svg:path
               │  ├─ :svg:path
               │  ├─ :svg:path
               │  ├─ :svg:path
               │  └─ :svg:path
               └─ :svg:g
                  ├─ :svg:path
                  ├─ :svg:path
                  ├─ :svg:path
                  ├─ :svg:path
                  ├─ :svg:path
                  └─ :svg:path
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-hash-code** — Rhodist could not tell what kind of element \<nz-hash-code> is.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (~) **:svg:svg** — Rhodist could not tell what kind of element <:svg:svg> is.
- (~) **:svg:defs** — Rhodist could not tell what kind of element <:svg:defs> is.
- (~) **:svg:linearGradient** — Rhodist could not tell what kind of element <:svg:linearGradient> is.
- (~) **:svg:stop** — Rhodist could not tell what kind of element <:svg:stop> is.
- (~) **:svg:stop** — Rhodist could not tell what kind of element <:svg:stop> is.
- (~) **:svg:stop** — Rhodist could not tell what kind of element <:svg:stop> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzHashCode
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzHashCode: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCheckList: [0.82, 0.54]
    Layout: [0.43, 0.90]
    NzQRCode: [0.35, 0.83]
    ThemeEditor: [0.33, 0.30]
    NzBreadCrumb: [0.24, 0.78]
    Toast: [0.12, 0.38]
    NzGraphEdge: [0.10, 0.57]
    NzResult: [0.08, 0.55]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.37 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.39 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.40 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.40 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.40 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.41 | 1 | [Toast](../leboncoin-spark-web/spark-ui-components-toast.md) |
| 0.41 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.41 | 1 | [NzResult](ng-zorro-antd-nzresult.md) |
| 0.41 | 1 | [Popover · playground-vue](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.41 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.42 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.42 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.42 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.42 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.42 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.42 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.43 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.43 | 1 | [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) |
| 0.43 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.43 | 1 | [Popover · @spark-ui/components](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.43 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.43 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.43 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.43 | 1 | [DropdownWithinDialog](../leboncoin-spark-web/spark-dropdownwithindialog.md) |
| 0.43 | 1 | [ProgressTracker](../leboncoin-spark-web/spark-ui-components-progresstracker.md) |
| 0.43 | 1 | [MenubarDemo](../huntabyte-bits-ui/docs-menubardemo.md) |
| 0.43 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.43 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.43 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.43 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.44 | 1 | [Popover · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-popover.md) |
| 0.44 | 1 | [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) |
| 0.44 | 1 | [ContextMenuDemoNested](../huntabyte-bits-ui/docs-contextmenudemonested.md) |
| 0.44 | 1 | [DropdownMenuScrollPaddingTest](../sveltejs-kit/tests-dropdownmenuscrollpaddingtest.md) |
| 0.44 | 2 | [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md), [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackpreview.md) |
| 0.44 | 1 | [PropsTable](../huntabyte-bits-ui/docs-propstable.md) |
| 0.44 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.44 | 1 | [Callout](../leboncoin-spark-web/spark-callout.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/hash-code/hash-code.component.ts`
- Read on 2026-12-02
- Fingerprint `1456ace87e65`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
