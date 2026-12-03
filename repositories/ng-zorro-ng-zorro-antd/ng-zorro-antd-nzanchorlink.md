---
component: NG-ZORRO/ng-zorro-antd#components/anchor/anchor-link.component.ts:NzAnchorLink
name: NzAnchorLink
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@cipchk"
ownerSource: codeowners
version: 22.2.1
score: 75.25
dimensions:
  accessibility: 1
  api-design: 0.7333
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.5952
  resilience: 0.3333
  security: 0.8696
  testing: 0.5385
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - validated-urls
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/footer/footer-item.component.ts:FooterItem
  - NG-ZORRO/ng-zorro-antd#components/badge/ribbon.component.ts:NzRibbon
  - leboncoin/spark-web#packages/components/src/menu/MenuLinkItem.tsx:Menu.LinkItem
  - NG-ZORRO/ng-zorro-antd#components/form/form-label.component.ts:NzFormLabel
  - ant-design/ant-design#components/menu/menu.tsx:InternalMenu
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 0d28fc1c95f1
---

# NzAnchorLink

[← all components](../../README.md) · 75.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@cipchk](https://github.com/cipchk) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzAnchorLink
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzAnchorLink"]{1.000, 1.000, 0.733, 0.000, 0.538, 0.595, 0.917, 1.000, 1.000, 0.333, 1.000, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 73% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzHref, nzTarget, nzTitle. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 67% | Every input declares its type. | Add types to every public input. Untyped: nzHref. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 43% | Raw bundle is 65563 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 2 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-link
├─ a
│  └─ span     text from prop  ·  when titleStr is true
└─ ng-content  slot: default  ·  when nzDirection is 'vertical'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-link** — Rhodist could not tell what kind of element \<nz-link> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzAnchorLink
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzAnchorLink: [0.93, 0.50] radius: 8, color: #1a7f37
    FooterItem: [0.82, 0.21]
    NzRibbon: [0.33, 0.51]
    Menu.LinkItem: [0.20, 0.81]
    NzFormLabel: [0.19, 0.10]
    InternalMenu: [0.19, 0.26]
    NzStatisticContentValue: [0.13, 0.24]
    NzMenuGroup: [0.11, 0.21]
    Row: [0.08, 0.63]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [FooterItem](ng-zorro-antd-footeritem.md) |
| 0.22 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.24 | 1 | [Menu.LinkItem](../leboncoin-spark-web/spark-ui-components-menu-linkitem.md) |
| 0.24 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.24 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.25 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.25 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |
| 0.25 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.26 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.26 | 11 | [NzAvatarGroup](ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](ng-zorro-antd-nzchecklistbutton.md), [NzContent](ng-zorro-antd-nzcontent.md), [NzFooter](ng-zorro-antd-nzfooter.md), [NzFormSplit](ng-zorro-antd-nzformsplit.md) and 5 more |
| 0.26 | 2 | [NzTabAddButton](ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](ng-zorro-antd-nztabclosebutton.md) |
| 0.26 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.27 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.27 | 1 | [NzOptionItemGroup](ng-zorro-antd-nzoptionitemgroup.md) |
| 0.27 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.27 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.27 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.27 | 1 | [GithubButton](ng-zorro-antd-githubbutton.md) |
| 0.27 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.27 | 1 | [NzTreeNodeBuiltinCheckbox](ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.27 | 1 | [MenuItemIndicator](../radix-ui-primitives/radix-ui-react-menu-menuitemindicator.md) |
| 0.27 | 1 | [Link](../tusen-ai-naive-ui/naive-ui-link.md) |
| 0.27 | 1 | [SortButton](../tusen-ai-naive-ui/naive-ui-sortbutton.md) |
| 0.28 | 1 | [Skeleton.Rectangle](../leboncoin-spark-web/spark-ui-components-skeleton-rectangle.md) |
| 0.28 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.28 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.28 | 1 | [Skeleton.Circle](../leboncoin-spark-web/spark-ui-components-skeleton-circle.md) |
| 0.28 | 1 | [TableCaption](../huntabyte-bits-ui/docs-tablecaption.md) |
| 0.28 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 11. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/anchor/anchor-link.component.ts`
- Read on 2026-12-02
- Fingerprint `0d28fc1c95f1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
