---
component: NG-ZORRO/ng-zorro-antd#components/float-button/float-button.component.ts:NzFloatButton
name: NzFloatButton
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@OriginRing"
ownerSource: codeowners
version: 22.2.1
score: 68.93
dimensions:
  accessibility: 0.5294
  api-design: 1
  code-quality: 0.9167
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5952
  resilience: 1
  security: 0.8696
  testing: 0.3077
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - button-name
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - interaction-tests
  - link-name
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - validated-urls
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/breadcrumb/breadcrumb.component.ts:NzBreadCrumb
  - NG-ZORRO/ng-zorro-antd#components/select/select-item.component.ts:NzSelectItem
  - NG-ZORRO/ng-zorro-antd#components/graph/graph-edge.component.ts:NzGraphEdge
  - NG-ZORRO/ng-zorro-antd#components/anchor/anchor-link.component.ts:NzAnchorLink
  - NG-ZORRO/ng-zorro-antd#components/cascader/cascader-option.component.ts:NzCascaderOption
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 27f2d582a699
---

# NzFloatButton

[← all components](../../README.md) · 68.9 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@OriginRing](https://github.com/OriginRing) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzFloatButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzFloatButton"]{0.529, 1.000, 1.000, 0.000, 0.308, 0.595, 0.917, 1.000, 1.000, 0.750, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 | 53%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzHref, nzTarget, nzType, nzIcon, nzDescription, nzShape, nzBadge, onNzOnClick. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Link names | Accessibility | 0% | Every link has a name assistive technology can announce. | Give every link a name assistive technology can announce, one that says where it goes: visible text, a labeling attribute, or a labeling relationship. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 98481 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 2 deep: 2 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-float-button
├─ a                        when nzHref is true
├─ button                   when nzHref is false
└─ nz-float-button-content  conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-float-button** — Rhodist could not tell what kind of element \<nz-float-button> is.
- (!) **a** — Interactive, with no accessible name.
- (!) **button** — Interactive, with no accessible name.
- (~) **nz-float-button-content** — Rhodist could not tell what kind of element \<nz-float-button-content> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzFloatButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzFloatButton: [0.93, 0.50] radius: 8, color: #1a7f37
    NzBreadCrumb: [0.82, 0.90]
    NzSelectItem: [0.39, 0.44]
    NzGraphEdge: [0.26, 0.48]
    NzAnchorLink: [0.23, 0.79]
    NzCascaderOption: [0.20, 0.65]
    NzColorBlock: [0.13, 0.72]
    NgAntdColorBlock: [0.12, 0.38]
    NzFloatButtonTop: [0.08, 0.39]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.36 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.37 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.37 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.37 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.38 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.38 | 1 | [NgAntdColorBlock](ng-zorro-antd-ngantdcolorblock.md) |
| 0.38 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.38 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.39 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.39 | 1 | [ConfigProvider](../ant-design-ant-design/antd-configprovider.md) |
| 0.40 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.40 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.40 | 1 | [Button](../ant-design-ant-design/antd-button.md) |
| 0.40 | 1 | [FooterItem](ng-zorro-antd-footeritem.md) |
| 0.40 | 1 | [NzSelectClear](ng-zorro-antd-nzselectclear.md) |
| 0.40 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.40 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.41 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.41 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.41 | 1 | [TooltipTrigger](../radix-ui-primitives/radix-ui-react-tooltip-tooltiptrigger.md) |
| 0.41 | 1 | [Link](../tusen-ai-naive-ui/naive-ui-link.md) |
| 0.41 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.41 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.41 | 1 | [Input.Password](../ant-design-ant-design/antd-input-password.md) |
| 0.41 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.41 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.41 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.41 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.41 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.42 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.42 | 1 | [NzDivider](ng-zorro-antd-nzdivider.md) |
| 0.42 | 1 | [NzTag](ng-zorro-antd-nztag.md) |
| 0.42 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.42 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.42 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.42 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.42 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.42 | 1 | [Chip](../acme-design-system/fixture-feature-vue-indirection-chip.md) |
| 0.42 | 1 | [RouterLink](../vuejs-router/vue-router-routerlink.md) |

## Where these numbers came from

- Source: `components/float-button/float-button.component.ts`
- Read on 2026-12-02
- Fingerprint `27f2d582a699`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
