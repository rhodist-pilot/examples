---
component: leboncoin/spark-web#documentation/helpers/Card/index.tsx:Card
name: Card
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 66.73
dimensions:
  accessibility: 1
  api-design: 0.875
  code-quality: 1
  composition: 1
  dependencies: 0.2972
  documentation: 0.0714
  i18n: 1
  performance: 0.8901
  resilience: 0.25
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - license-compatibility
  - null-tolerance
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - leboncoin/spark-web#packages/components/src/menu/MenuLinkItem.tsx:Menu.LinkItem
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/footer/footer-item.component.ts:FooterItem
  - leboncoin/spark-web#packages/components/src/select/SelectTrigger.tsx:Select.Trigger
  - leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarClearButton
  - leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarSelectAllButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0baf17c90362
---

# Card

[← all components](../../README.md) · 66.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Card
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Card"]{1.000, 1.000, 0.875, 0.071, 0.000, 0.890, 1.000, 0.297, 1.000, 0.250, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 88% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 | 89% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 30%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 25%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className, description, href, isExternalLink. |
| License compatibility | Dependencies | 0% | Every dependency carries a license the organization allows. | Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Input defaults | API Design | 25% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 4 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
a
└─ div          text from prop
   ├─ children  text from prop  ·  slot: default
   └─ Fragment  when description is true
      ├─ hr
      └─ p      text from prop
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Card
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Card: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu.LinkItem: [0.82, 0.90]
    FooterItem: [0.41, 0.53]
    Select.Trigger: [0.29, 0.74]
    Table.BulkBarClearButton +1 tied: [0.24, 0.72]
    IconWrapper: [0.18, 0.79]
    Table.BulkBarSelectedCount: [0.14, 0.81]
    NzAnchorLink: [0.09, 0.71]
    A: [0.08, 0.39]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [Menu.LinkItem](spark-ui-components-menu-linkitem.md) |
| 0.33 | 1 | [FooterItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footeritem.md) |
| 0.34 | 1 | [Select.Trigger](spark-ui-components-select-trigger.md) |
| 0.34 | 2 | [Table.BulkBarClearButton](spark-ui-components-table-bulkbarclearbutton.md), [Table.BulkBarSelectAllButton](spark-ui-components-table-bulkbarselectallbutton.md) |
| 0.35 | 1 | [IconWrapper](../ant-design-ant-design/antd-iconwrapper.md) |
| 0.35 | 1 | [Table.BulkBarSelectedCount](spark-ui-components-table-bulkbarselectedcount.md) |
| 0.35 | 1 | [NzAnchorLink](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) |
| 0.35 | 1 | [A](../huntabyte-bits-ui/docs-a.md) |
| 0.35 | 1 | [MobileLink](../huntabyte-bits-ui/docs-mobilelink.md) |
| 0.35 | 1 | [Combobox.ItemText](spark-ui-components-combobox-itemtext.md) |
| 0.36 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.36 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.36 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.36 | 1 | [ScrollingList.SkipButton](spark-ui-components-scrollinglist-skipbutton.md) |
| 0.37 | 1 | [Link](../tusen-ai-naive-ui/naive-ui-link.md) |
| 0.37 | 1 | [Slider.Thumb](spark-ui-components-slider-thumb.md) |
| 0.37 | 1 | [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md) |
| 0.37 | 1 | [Badge](../acme-design-system/fixture-feature-react-wrapper-badge.md) |
| 0.37 | 1 | [Breadcrumb.CurrentPage](spark-ui-components-breadcrumb-currentpage.md) |
| 0.37 | 1 | [CircularMeter.Label](spark-ui-components-circularmeter-label.md) |
| 0.37 | 1 | [SidebarSponsorMobile](../huntabyte-bits-ui/docs-sidebarsponsormobile.md) |
| 0.37 | 2 | [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) |
| 0.37 | 1 | [SegmentedGauge.Label](spark-ui-components-segmentedgauge-label.md) |
| 0.37 | 2 | [Meter.Label](spark-ui-components-meter-label.md), [Progress.Label](spark-ui-components-progress-label.md) |
| 0.37 | 1 | [Combobox.Trigger](spark-ui-components-combobox-trigger.md) |
| 0.37 | 1 | [Drawer.Body](spark-ui-components-drawer-body.md) |
| 0.37 | 1 | [Divider.Content](spark-ui-components-divider-content.md) |
| 0.37 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.38 | 1 | [Dropdown.ItemText](spark-ui-components-dropdown-itemtext.md) |
| 0.38 | 2 | [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md), [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md) |
| 0.38 | 1 | [Dropdown.Items](spark-ui-components-dropdown-items.md) |
| 0.38 | 2 | [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md), [AlertDialog.Header](spark-ui-components-alertdialog-header.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `documentation/helpers/Card/index.tsx`
- Read on 2026-12-02
- Fingerprint `0baf17c90362`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
