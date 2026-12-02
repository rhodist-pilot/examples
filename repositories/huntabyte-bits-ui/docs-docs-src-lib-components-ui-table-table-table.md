---
component: huntabyte/bits-ui#docs/src/lib/components/ui/table/table.svelte:Table
name: Table
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 55.42
dimensions:
  accessibility: null
  api-design: 0.2
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 1
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/markdown/table.svelte:Table
  - huntabyte/bits-ui#docs/src/lib/components/ui/alert/alert-description.svelte:AlertDescription
  - huntabyte/bits-ui#docs/src/lib/components/steps.svelte:Steps
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeterContent.tsx:CircularMeter.Content
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-meta-cell.ts:NzListItemMetaDescription
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: "9321e1693029"
---

# Table

[← all components](../../README.md) · 55.4 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Table
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Table"]{1.000, 0.200, 0.000, 0.000, 1.000, 0.917, 1.000, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 20%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 2 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: class, children. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: class, children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 101222 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Dependency weight | Performance | 48% | The component delivers 106.5 KB of code from outside its repository, most of it from tailwind-merge, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ table
   └─ slot  slot: default
```

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Table](docs-docs-src-lib-components-markdown-table-table.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Table
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Table · docs +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDescription: [0.82, 0.50]
    Steps: [0.61, 0.50]
    CircularMeter.Content: [0.36, 0.77]
    NzListItemMetaDescription: [0.30, 0.85]
    NzDropdownMenu: [0.26, 0.85]
    InputGroupLabel: [0.18, 0.59]
    InputOTP.Group: [0.12, 0.90]
    InputOTP.Separator: [0.08, 0.88]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Table · docs](docs-docs-src-lib-components-markdown-table-table.md) |
| 0.13 | 1 | [AlertDescription](docs-alertdescription.md) |
| 0.14 | 1 | [Steps](docs-steps.md) |
| 0.16 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.16 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.17 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.17 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.18 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.18 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.18 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.19 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.19 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.19 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.19 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.20 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.20 | 1 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md) |
| 0.20 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.20 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.20 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.20 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.21 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.21 | 1 | [CommandGroupItems](bits-ui-commandgroupitems.md) |
| 0.21 | 1 | [FooterCol](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footercol.md) |
| 0.21 | 1 | [FormFieldDynamicUIView](../leboncoin-spark-ios/spark-formfielddynamicuiview.md) |
| 0.21 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.21 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.21 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.21 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.21 | 1 | [AspectRatio](bits-ui-aspectratio.md) |
| 0.21 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.21 | 1 | [SwitchDemo](docs-switchdemo.md) |
| 0.21 | 1 | [ToggleDemo](docs-toggledemo.md) |
| 0.21 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.21 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.21 | 2 | [CheckboxDemo](docs-checkboxdemo.md), [LabelDemo](docs-labeldemo.md) |
| 0.22 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/ui/table/table.svelte`
- Read on 2026-12-02
- Fingerprint `9321e1693029`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
