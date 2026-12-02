---
component: leboncoin/spark-web#packages/components/src/collapsible/Root.tsx:Root
name: Root
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 84.5
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9474
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.6875
  i18n: 1
  performance: 0.697
  resilience: 1
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - usage-examples
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/link-box/LinkBox.tsx:LinkBox
  - leboncoin/spark-web#packages/components/src/collapsible/Content.tsx:Collapsible.Content
  - leboncoin/spark-web#packages/components/src/collapsible/Trigger.tsx:Collapsible.Trigger
  - leboncoin/spark-web#packages/components/src/link-box/LinkBoxLink.tsx:LinkBox.Link
  - leboncoin/spark-web#packages/components/src/card/Card.tsx:Card
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8f90fd220a13
---

# Root

[← all components](../../README.md) · 84.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Root
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Root"]{1.000, 0.800, 0.688, 0.740, 0.697, 0.947, 0.635, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Collapsible.Root  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Collapsible.Root | `@base-ui/react/collapsible` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Root
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Root: [0.93, 0.50] radius: 8, color: #1a7f37
    LinkBox: [0.82, 0.27]
    Collapsible.Content +1 tied: [0.20, 0.50]
    LinkBox.Link: [0.18, 0.31]
    Card: [0.14, 0.53]
    Typography: [0.13, 0.10]
    Tag: [0.11, 0.26]
    RadioLabel +1 tied: [0.09, 0.27]
    Avatar.Image: [0.08, 0.41]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 1 | [LinkBox](spark-ui-components-linkbox.md) |
| 0.15 | 2 | [Collapsible.Content](spark-ui-components-collapsible-content.md), [Collapsible.Trigger](spark-ui-components-collapsible-trigger.md) |
| 0.15 | 1 | [LinkBox.Link](spark-ui-components-linkbox-link.md) |
| 0.16 | 1 | [Card](spark-ui-components-card.md) |
| 0.16 | 1 | [Typography](../ant-design-ant-design/antd-typography.md) |
| 0.16 | 1 | [Tag](spark-ui-components-tag.md) |
| 0.17 | 2 | [RadioLabel](spark-ui-components-radiolabel.md), [SwitchLabel](spark-ui-components-switchlabel.md) |
| 0.17 | 1 | [Avatar.Image](spark-ui-components-avatar-image.md) |
| 0.18 | 1 | [TextareaGroup](spark-ui-components-textareagroup.md) |
| 0.18 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.19 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.19 | 1 | [CheckboxLabel](spark-ui-components-checkboxlabel.md) |
| 0.19 | 1 | [Form](../ant-design-compatible/ant-design-compatible-form.md) |
| 0.20 | 1 | [Menu.Separator](spark-ui-components-menu-separator.md) |
| 0.20 | 1 | [Card.Content](spark-ui-components-card-content.md) |
| 0.20 | 1 | [Avatar.User](spark-ui-components-avatar-user.md) |
| 0.20 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.20 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.21 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.21 | 5 | [AlertDialog.Portal](spark-ui-components-alertdialog-portal.md), [Dialog.Portal](spark-ui-components-dialog-portal.md), [Drawer.Portal](spark-ui-components-drawer-portal.md), [InputGroup.LeadingIcon](spark-ui-components-inputgroup-leadingicon.md), [InputGroup.TrailingIcon](spark-ui-components-inputgroup-trailingicon.md) |
| 0.21 | 1 | [Menu](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.21 | 1 | [AnchorAdapter](../tusen-ai-naive-ui/naive-ui-anchoradapter.md) |
| 0.21 | 1 | [Progress.Track](spark-ui-components-progress-track.md) |
| 0.21 | 2 | [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) |
| 0.21 | 1 | [TextLink](spark-ui-components-textlink.md) |
| 0.21 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.21 | 1 | [TsConfigProvider](../tusen-ai-naive-ui/naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.21 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.21 | 4 | [FormItemCol](../tusen-ai-naive-ui/naive-ui-formitemcol.md), [FormItemGridItem](../tusen-ai-naive-ui/naive-ui-formitemgriditem.md), [FormItemRow](../tusen-ai-naive-ui/naive-ui-formitemrow.md), [Tooltip](../tusen-ai-naive-ui/naive-ui-tooltip.md) |
| 0.21 | 1 | [Pagination](spark-ui-components-pagination.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/collapsible/Root.tsx`
- Read on 2026-12-02
- Fingerprint `8f90fd220a13`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
