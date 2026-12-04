---
component: leboncoin/spark-web#packages/components/src/icon/Icon.tsx:Icon
name: Icon
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 77.62
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.9167
  composition: 1
  dependencies: 0.8819
  documentation: 0.8125
  i18n: 1
  performance: 0.1667
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - null-tolerance
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/accessible-icon/src/accessible-icon.tsx:AccessibleIcon
  - leboncoin/spark-web#packages/components/src/carousel/CarouselControls.tsx:Carousel.Controls
  - leboncoin/spark-web#packages/components/src/avatar/AvatarPlaceholder.tsx:Avatar.Placeholder
  - leboncoin/spark-web#packages/components/src/carousel/CarouselSlides.tsx:Carousel.Slides
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-meta-cell.ts:NzListItemMetaAvatar
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 80738cf429ee
---

# Icon

[← all components](../../README.md) · 77.6 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Icon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Icon"]{1.000, 0.667, 0.813, 0.700, 0.167, 0.917, 0.882, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 6 of 7 | 81% |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 | 88% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Peer dependencies | Dependencies | 25% | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
└─ VisuallyHidden  text from prop  ·  when label is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [VisuallyHidden](spark-ui-components-visuallyhidden.md) | `../visually-hidden` | 66.5 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TableColumnHeader](spark-ui-components-tablecolumnheader.md) | 58.7 |
| [ScrollingList.NextButton](spark-ui-components-scrollinglist-nextbutton.md) | 69.7 |
| [ScrollingList.PrevButton](spark-ui-components-scrollinglist-prevbutton.md) | 69.7 |
| [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md) | 71.1 |
| [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) | 71.1 |
| [Dropdown.LeadingIcon](spark-ui-components-dropdown-leadingicon.md) | 71.2 |
| [Select.LeadingIcon](spark-ui-components-select-leadingicon.md) | 71.2 |
| [Combobox.LeadingIcon](spark-ui-components-combobox-leadingicon.md) | 71.7 |
| [FormField.StateMessage](spark-ui-components-formfield-statemessage.md) | 73.5 |
| [InputIcon](spark-ui-components-inputicon.md) | 74.9 |
| [CheckboxInput](spark-ui-components-checkboxinput.md) | 76.4 |
| [Select.Trigger](spark-ui-components-select-trigger.md) | 76.7 |
| [RatingDisplayStar](spark-ui-components-ratingdisplaystar.md) | 76.9 |
| [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md) | 77.0 |
| [FileUpload.RejectedFileDeleteTrigger](spark-ui-components-fileupload-rejectedfiledeletetrigger.md) | 77.0 |
| [RatingStar](spark-ui-components-ratingstar.md) | 77.1 |
| [Popover.CloseButton](spark-ui-components-popover-closebutton.md) | 77.4 |
| [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) | 77.9 |
| [Avatar.Action](spark-ui-components-avatar-action.md) | 78.5 |
| [Combobox.ClearButton](spark-ui-components-combobox-clearbutton.md) | 78.8 |
| [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) | 80.2 |
| [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md) | 80.5 |
| [FileUpload.AcceptedFile](spark-ui-components-fileupload-acceptedfile.md) | 80.7 |
| [FileUpload.RejectedFile](spark-ui-components-fileupload-rejectedfile.md) | 80.8 |
| [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md) | 81.2 |
| [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) | 81.2 |
| [Menu.SubmenuTrigger](spark-ui-components-menu-submenutrigger.md) | 81.6 |
| [Tabs.List](spark-ui-components-tabs-list.md) | 81.7 |
| [InputGroup.ClearButton](spark-ui-components-inputgroup-clearbutton.md) | 82.3 |
| [Menu.LinkItem](spark-ui-components-menu-linkitem.md) | 83.5 |
| [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md) | 83.8 |
| [Menu.RadioItem](spark-ui-components-menu-radioitem.md) | 83.8 |

## How it compares

```mermaid
quadrantChart
    title Icon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Icon: [0.93, 0.50] radius: 8, color: #1a7f37
    AccessibleIcon: [0.82, 0.46]
    Carousel.Controls: [0.60, 0.67]
    Avatar.Placeholder: [0.42, 0.47]
    Carousel.Slides: [0.37, 0.61]
    NzListItemMetaAvatar: [0.30, 0.10]
    UploadFileList: [0.22, 0.23]
    Skeleton.Node: [0.10, 0.50]
    Space.Addon: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.13 | 1 | [Carousel.Controls](spark-ui-components-carousel-controls.md) |
| 0.15 | 1 | [Avatar.Placeholder](spark-ui-components-avatar-placeholder.md) |
| 0.15 | 1 | [Carousel.Slides](spark-ui-components-carousel-slides.md) |
| 0.16 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.16 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.17 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.17 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.17 | 1 | [ScrollingList.Controls](spark-ui-components-scrollinglist-controls.md) |
| 0.17 | 1 | [CircularMeter.Content](spark-ui-components-circularmeter-content.md) |
| 0.18 | 2 | [AnimatedButtons](spark-animatedbuttons.md), [Carousel.Viewport](spark-ui-components-carousel-viewport.md) |
| 0.18 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.18 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.18 | 1 | [Carousel.PagePicker](spark-ui-components-carousel-pagepicker.md) |
| 0.18 | 1 | [PurePanel](../ant-design-ant-design/antd-components-message-purepanel-purepanel.md) |
| 0.18 | 1 | [NavigationBarItemLayout](../leboncoin-spark-android/spark-catalog-navigationbaritemlayout.md) |
| 0.18 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.19 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.19 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.19 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.19 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.19 | 1 | [ToastProvider](spark-ui-components-toastprovider.md) |
| 0.19 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.19 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.19 | 1 | [InputOTP.Separator](spark-ui-components-inputotp-separator.md) |
| 0.19 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.20 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.20 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.20 | 1 | [Row](../tusen-ai-naive-ui/naive-ui-row.md) |
| 0.20 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.20 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.20 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.20 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.20 | 1 | [Skeleton.Avatar](../ant-design-ant-design/antd-skeleton-avatar.md) |
| 0.20 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/icon/Icon.tsx`
- Read on 2026-12-04
- Fingerprint `80738cf429ee`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
