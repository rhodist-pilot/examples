---
component: NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/footer/footer-item.component.ts:FooterItem
name: FooterItem
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 0.0.0-NOT-USED
score: 68.1
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 0.9
  composition: 1
  dependencies: 1
  documentation: 0.0714
  i18n: 0.6667
  performance: 1
  resilience: 0
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - edge-case-coverage
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - NG-ZORRO/ng-zorro-antd#components/anchor/anchor-link.component.ts:NzAnchorLink
  - leboncoin/spark-web#packages/components/src/menu/MenuLinkItem.tsx:Menu.LinkItem
  - NG-ZORRO/ng-zorro-antd#components/statistic/statistic-content-value.component.ts:NzStatisticContentValue
  - NG-ZORRO/ng-zorro-antd#components/badge/ribbon.component.ts:NzRibbon
  - tusen-ai/naive-ui#src/anchor/src/Link.tsx:Link
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 99ff148d3a2f
---

# FooterItem

[← all components](../../README.md) · 68.1 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FooterItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["FooterItem"]{1.000, 1.000, 0.800, 0.071, 0.000, 1.000, 0.900, 1.000, 0.667, 0.000, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 7 | 90% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: icon, link, title, description. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `scripts/site/doc/app/footer/footer-item.component.ts:1` | `no-unused-vars` | error | Identifier 'Input' is imported but never used. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 3 deep: 1 interactive, 4 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
app-footer-item
├─ a             text from i18n  ·  when link is true
│  └─ nz-icon    when icon is true
├─ span          name "-"  ·  when description is true
├─ span          text from i18n  ·  when description is true
└─ ng-content    slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **app-footer-item** — Rhodist could not tell what kind of element \<app-footer-item> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title FooterItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FooterItem: [0.93, 0.50] radius: 8, color: #1a7f37
    NzAnchorLink: [0.82, 0.69]
    Menu.LinkItem: [0.48, 0.90]
    NzStatisticContentValue: [0.23, 0.56]
    NzRibbon: [0.15, 0.72]
    Link: [0.12, 0.68]
    LoadingBarProvider: [0.09, 0.38]
    CollapseItemContent: [0.09, 0.50]
    NzFormLabel: [0.08, 0.41]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.20 | 1 | [Menu.LinkItem](../leboncoin-spark-web/spark-ui-components-menu-linkitem.md) |
| 0.24 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.26 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.26 | 1 | [Link](../tusen-ai-naive-ui/naive-ui-link.md) |
| 0.27 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.27 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.27 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.27 | 11 | [NzAvatarGroup](ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](ng-zorro-antd-nzchecklistbutton.md), [NzContent](ng-zorro-antd-nzcontent.md), [NzFooter](ng-zorro-antd-nzfooter.md), [NzFormSplit](ng-zorro-antd-nzformsplit.md) and 5 more |
| 0.27 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.28 | 1 | [GithubButton](ng-zorro-antd-githubbutton.md) |
| 0.28 | 1 | [NzSubmenuInlineChild](ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.28 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.28 | 1 | [SelectionMenu](../tusen-ai-naive-ui/naive-ui-selectionmenu.md) |
| 0.28 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.28 | 1 | [NzTreeNodeBuiltinCheckbox](ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.28 | 1 | [SortButton](../tusen-ai-naive-ui/naive-ui-sortbutton.md) |
| 0.28 | 1 | [MenuItemIndicator](../radix-ui-primitives/radix-ui-react-menu-menuitemindicator.md) |
| 0.28 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.29 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.29 | 1 | [BaseAnchor](../tusen-ai-naive-ui/naive-ui-baseanchor.md) |
| 0.29 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.29 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.29 | 1 | [TableCaption](../huntabyte-bits-ui/docs-tablecaption.md) |
| 0.29 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.29 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.29 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.29 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.29 | 2 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 11. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scripts/site/doc/app/footer/footer-item.component.ts`
- Read on 2026-12-02
- Fingerprint `99ff148d3a2f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
