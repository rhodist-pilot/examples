---
component: NG-ZORRO/ng-zorro-antd#components/page-header/page-header.component.ts:NzPageHeader
name: NzPageHeader
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@CK110"
ownerSource: codeowners
version: 22.2.1
score: 69.44
dimensions:
  accessibility: 0.4737
  api-design: 0.9167
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.7864
  resilience: 0.3
  security: 1
  testing: 0.5385
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - accessibility-tests
  - button-name
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - keyboard-operability
  - loading-state-handling
  - semantic-elements
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-meta.component.ts:NzListItemMeta
  - NG-ZORRO/ng-zorro-antd#components/spin/spin.component.ts:NzSpin
  - NG-ZORRO/ng-zorro-antd#components/input/input-wrapper.component.ts:NzInputWrapper
  - NG-ZORRO/ng-zorro-antd#components/space/space.component.ts:NzSpace
  - NG-ZORRO/ng-zorro-antd#components/collapse/collapse-panel.component.ts:NzCollapsePanel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e41f17a0dd50
---

# NzPageHeader

[← all components](../../README.md) · 69.4 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@CK110](https://github.com/CK110) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzPageHeader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzPageHeader"]{0.474, 1.000, 0.917, 0.000, 0.538, 0.786, 0.938, 1.000, 0.300, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 6 | 47%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 92% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 79% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 30%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzBackIcon, nzTitle, nzSubtitle, nzGhost, onNzBack. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 8 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

16 elements, nested 6 deep: 2 interactive, 5 shown only under a condition, and 8 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-page-header
├─ ng-content           slot: nz-breadcrumb[nz-page-header-breadcrumb]
├─ div
│  ├─ div
│  │  ├─ div            when nzBackIcon is provided and enableBackButton is true
│  │  │  └─ div         role="button"
│  │  │     └─ nz-icon
│  │  ├─ ng-content     slot: nz-avatar[nz-page-header-avatar]
│  │  ├─ span           when nzTitle is true
│  │  ├─ ng-content     slot: nz-page-header-title, [nz-page-header-title]  ·  when nzTitle is false
│  │  ├─ span           when nzSubtitle is true
│  │  ├─ ng-content     slot: nz-page-header-subtitle, [nz-page-header-subtitle]  ·  when nzSubtitle is false
│  │  └─ ng-content     slot: nz-page-header-tags, [nz-page-header-tags]
│  └─ ng-content        slot: nz-page-header-extra, [nz-page-header-extra]
├─ ng-content           slot: nz-page-header-content, [nz-page-header-content]
└─ ng-content           slot: nz-page-header-footer, [nz-page-header-footer]
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-page-header** — Rhodist could not tell what kind of element \<nz-page-header> is.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzPageHeader
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzPageHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    NzListItemMeta: [0.82, 0.38]
    NzSpin: [0.61, 0.76]
    NzInputWrapper: [0.60, 0.90]
    NzSpace: [0.39, 0.50]
    NzCollapsePanel: [0.27, 0.56]
    NzComment: [0.17, 0.29]
    NzResult: [0.16, 0.50]
    NzEmpty: [0.08, 0.60]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md) |
| 0.36 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.36 | 1 | [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) |
| 0.37 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.37 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |
| 0.38 | 1 | [NzComment](ng-zorro-antd-nzcomment.md) |
| 0.38 | 1 | [NzResult](ng-zorro-antd-nzresult.md) |
| 0.38 | 1 | [NzEmpty](ng-zorro-antd-nzempty.md) |
| 0.39 | 2 | [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md), [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackpreview.md) |
| 0.39 | 1 | [App](ng-zorro-antd-app.md) |
| 0.39 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.40 | 1 | [NzPopconfirm](ng-zorro-antd-nzpopconfirm.md) |
| 0.40 | 1 | [NzTreeNode](ng-zorro-antd-nztreenode.md) |
| 0.40 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.40 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.40 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.40 | 1 | [Radio](../ant-design-ant-design/antd-radio.md) |
| 0.41 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.41 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.41 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |
| 0.41 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.41 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.42 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.42 | 1 | [NzButton](ng-zorro-antd-nzbutton.md) |
| 0.42 | 1 | [NzRadio](ng-zorro-antd-nzradio.md) |
| 0.42 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.42 | 1 | [NzSwitch](ng-zorro-antd-nzswitch.md) |
| 0.42 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.42 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.42 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.42 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.43 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.43 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.43 | 1 | [NzMenuItem](ng-zorro-antd-nzmenuitem.md) |
| 0.43 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.43 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.43 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.43 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/page-header/page-header.component.ts`
- Read on 2026-12-02
- Fingerprint `e41f17a0dd50`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
