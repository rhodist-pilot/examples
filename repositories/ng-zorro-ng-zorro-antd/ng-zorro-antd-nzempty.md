---
component: NG-ZORRO/ng-zorro-antd#components/empty/empty.component.ts:NzEmpty
name: NzEmpty
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 71.03
dimensions:
  accessibility: 1
  api-design: 0.8667
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.4103
  resilience: 0.1667
  security: 0.8696
  testing: 0.44
  token-compliance: 1
  versioning: 1
findings: 19
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - loading-state-handling
  - null-tolerance
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - validated-urls
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/space/space.component.ts:NzSpace
  - NG-ZORRO/ng-zorro-antd#components/statistic/statistic.component.ts:NzStatistic
  - NG-ZORRO/ng-zorro-antd#components/graph/graph-node.component.ts:NzGraphNode
  - NG-ZORRO/ng-zorro-antd#components/spin/spin.component.ts:NzSpin
  - NG-ZORRO/ng-zorro-antd#components/graph/graph-edge.component.ts:NzGraphEdge
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: "50740e427368"
---

# NzEmpty

[← all components](../../README.md) · 71.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzEmpty
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzEmpty"]{1.000, 1.000, 0.867, 0.000, 0.440, 0.410, 0.938, 1.000, 0.167, 0.750, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 87% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 41%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 17%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzNotFoundImage, nzNotFoundContent, nzNotFoundFooter. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 75987 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Compressed bundle size | Performance | 24% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 12919 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 3 deep: 0 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-empty
├─ div
│  ├─ img               when isImageBuildIn is false
│  ├─ nz-empty-simple   when nzNotFoundImage is 'simple'
│  └─ nz-empty-default  when nzNotFoundImage is not 'simple'
├─ p                    when nzNotFoundContent is provided
└─ div                  when nzNotFoundFooter is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-empty** — Rhodist could not tell what kind of element \<nz-empty> is.
- (~) **nz-empty-simple** — Rhodist could not tell what kind of element \<nz-empty-simple> is.
- (~) **nz-empty-default** — Rhodist could not tell what kind of element \<nz-empty-default> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzEmpty
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzEmpty: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSpace: [0.82, 0.44]
    NzStatistic: [0.64, 0.47]
    NzGraphNode: [0.62, 0.46]
    NzSpin: [0.60, 0.59]
    NzGraphEdge: [0.19, 0.46]
    Avatar: [0.10, 0.58]
    NzStep: [0.09, 0.10]
    NzCardMeta: [0.08, 0.73]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.26 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.26 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.26 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.30 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.30 | 1 | [Avatar](../radix-ui-primitives/radix-ui-react-avatar-avatar.md) |
| 0.31 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.31 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.31 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.31 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.31 | 1 | [PasswordToggleField](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.32 | 1 | [NzDivider](ng-zorro-antd-nzdivider.md) |
| 0.32 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.32 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.32 | 1 | [NzTreeView](ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.33 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.33 | 1 | [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md) |
| 0.33 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.33 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.33 | 1 | [NzListEmpty](ng-zorro-antd-nzlistempty.md) |
| 0.33 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.33 | 1 | [NzSelectPlaceholder](ng-zorro-antd-nzselectplaceholder.md) |
| 0.34 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.34 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.34 | 1 | [Card](../leboncoin-spark-web/spark-ui-components-card.md) |
| 0.34 | 2 | [Combobox](../leboncoin-spark-web/spark-ui-components-combobox.md), [Dropdown](../leboncoin-spark-web/spark-ui-components-dropdown.md) |
| 0.34 | 1 | [FormField](../radix-ui-primitives/radix-ui-react-form-formfield.md) |
| 0.34 | 1 | [Marquee](../tusen-ai-naive-ui/naive-ui-marquee.md) |
| 0.34 | 1 | [Tabs](../radix-ui-primitives/radix-ui-react-tabs-tabs.md) |
| 0.34 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.34 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.35 | 1 | [CascaderOption](../tusen-ai-naive-ui/naive-ui-cascaderoption.md) |
| 0.35 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.35 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.35 | 1 | [Tooltip · @radix-ui/react-tooltip](../radix-ui-primitives/radix-ui-react-tooltip-tooltip.md) |
| 0.35 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.35 | 1 | [Form](../radix-ui-primitives/radix-ui-react-form-form.md) |
| 0.35 | 1 | [Tooltip · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.35 | 1 | [Statistic](../tusen-ai-naive-ui/naive-ui-statistic.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/empty/empty.component.ts`
- Read on 2026-12-02
- Fingerprint `50740e427368`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
