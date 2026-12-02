---
component: leboncoin/spark-web#packages/components/src/switch/SwitchLabel.tsx:SwitchLabel
name: SwitchLabel
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 78.33
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 1
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.8125
  i18n: null
  performance: 0.7292
  resilience: 0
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
  - input-defaults
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/radio-group/RadioLabel.tsx:RadioLabel
  - leboncoin/spark-web#packages/components/src/link-box/LinkBoxLink.tsx:LinkBox.Link
  - leboncoin/spark-web#packages/components/src/collapsible/Content.tsx:Collapsible.Content
  - leboncoin/spark-web#packages/components/src/collapsible/Trigger.tsx:Collapsible.Trigger
  - leboncoin/spark-web#packages/components/src/tag/Tag.tsx:Tag
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 91635b4ebf19
---

# SwitchLabel

[← all components](../../README.md) · 78.3 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SwitchLabel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SwitchLabel"]{1.000, 0.667, 0.813, 0.740, 0.729, 1.000, 0.635, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 6 of 7 | 81% |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 3 of 5 | 73% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Label
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Label](spark-ui-components-label.md) | `../label` | 76.8 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) | 63.2 |
| [Form](../tailwindlabs-headlessui/playground-vue-form.md) | 64.0 |
| [Tabs](../tailwindlabs-headlessui/playground-vue-tabs.md) | 65.4 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [RadioLabel](spark-ui-components-radiolabel.md) | identical |

## How it compares

```mermaid
quadrantChart
    title SwitchLabel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SwitchLabel +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    LinkBox.Link: [0.82, 0.56]
    Collapsible.Content +1 tied: [0.78, 0.90]
    Tag: [0.60, 0.47]
    Avatar.Image: [0.52, 0.74]
    CheckboxLabel: [0.23, 0.45]
    Card.Content: [0.20, 0.74]
    Avatar.User: [0.09, 0.83]
    Menu.Separator: [0.08, 0.55]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [RadioLabel](spark-ui-components-radiolabel.md) |
| 0.07 | 1 | [LinkBox.Link](spark-ui-components-linkbox-link.md) |
| 0.08 | 2 | [Collapsible.Content](spark-ui-components-collapsible-content.md), [Collapsible.Trigger](spark-ui-components-collapsible-trigger.md) |
| 0.10 | 1 | [Tag](spark-ui-components-tag.md) |
| 0.11 | 1 | [Avatar.Image](spark-ui-components-avatar-image.md) |
| 0.14 | 1 | [CheckboxLabel](spark-ui-components-checkboxlabel.md) |
| 0.14 | 1 | [Card.Content](spark-ui-components-card-content.md) |
| 0.16 | 1 | [Avatar.User](spark-ui-components-avatar-user.md) |
| 0.16 | 1 | [Menu.Separator](spark-ui-components-menu-separator.md) |
| 0.16 | 1 | [AnchorAdapter](../tusen-ai-naive-ui/naive-ui-anchoradapter.md) |
| 0.16 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.16 | 1 | [Table.Cell](spark-ui-components-table-cell.md) |
| 0.17 | 1 | [SelectionMenu](../tusen-ai-naive-ui/naive-ui-selectionmenu.md) |
| 0.17 | 1 | [LinkBox](spark-ui-components-linkbox.md) |
| 0.17 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.17 | 1 | [Root](spark-ui-components-root.md) |
| 0.17 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.17 | 5 | [AlertDialog.Portal](spark-ui-components-alertdialog-portal.md), [Dialog.Portal](spark-ui-components-dialog-portal.md), [Drawer.Portal](spark-ui-components-drawer-portal.md), [InputGroup.LeadingIcon](spark-ui-components-inputgroup-leadingicon.md), [InputGroup.TrailingIcon](spark-ui-components-inputgroup-trailingicon.md) |
| 0.17 | 1 | [TextLink](spark-ui-components-textlink.md) |
| 0.17 | 1 | [Avatar.Action](spark-ui-components-avatar-action.md) |
| 0.17 | 2 | [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) |
| 0.17 | 1 | [Progress.Track](spark-ui-components-progress-track.md) |
| 0.17 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.17 | 1 | [TsConfigProvider](../tusen-ai-naive-ui/naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.17 | 1 | [FilterButton](../tusen-ai-naive-ui/naive-ui-filterbutton.md) |
| 0.18 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.18 | 4 | [FormItemCol](../tusen-ai-naive-ui/naive-ui-formitemcol.md), [FormItemGridItem](../tusen-ai-naive-ui/naive-ui-formitemgriditem.md), [FormItemRow](../tusen-ai-naive-ui/naive-ui-formitemrow.md), [Tooltip](../tusen-ai-naive-ui/naive-ui-tooltip.md) |
| 0.18 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.18 | 3 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/switch/SwitchLabel.tsx`
- Read on 2026-12-02
- Fingerprint `91635b4ebf19`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
