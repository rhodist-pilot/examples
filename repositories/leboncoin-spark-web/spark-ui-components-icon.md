---
component: leboncoin/spark-web#packages/components/src/icon/Icon.tsx:Icon
name: Icon
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 78.97
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.9474
  composition: 1
  dependencies: 0.6354
  documentation: 0.8125
  i18n: 1
  performance: 0.697
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - null-tolerance
  - peer-dependency-correctness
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
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 7a4ce70c9b33
---

# Icon

[← all components](../../README.md) · 79.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Icon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Icon"]{1.000, 0.667, 0.813, 0.700, 0.697, 0.947, 0.635, 1.000, 0.000, 1.000, 1.000, 1.000}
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
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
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
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
└─ VisuallyHidden  text from prop  ·  when label is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [VisuallyHidden](spark-ui-components-visuallyhidden.md) | `../visually-hidden` | 64.7 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TableColumnHeader](spark-ui-components-tablecolumnheader.md) | 56.7 |
| [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md) | 70.7 |
| [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) | 70.7 |
| [ScrollingList.NextButton](spark-ui-components-scrollinglist-nextbutton.md) | 70.9 |
| [ScrollingList.PrevButton](spark-ui-components-scrollinglist-prevbutton.md) | 70.9 |
| [Dropdown.LeadingIcon](spark-ui-components-dropdown-leadingicon.md) | 72.2 |
| [Select.LeadingIcon](spark-ui-components-select-leadingicon.md) | 72.2 |
| [Combobox.LeadingIcon](spark-ui-components-combobox-leadingicon.md) | 72.8 |
| [FormField.StateMessage](spark-ui-components-formfield-statemessage.md) | 74.8 |
| [InputIcon](spark-ui-components-inputicon.md) | 76.0 |
| [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) | 77.3 |
| [Select.Trigger](spark-ui-components-select-trigger.md) | 77.5 |
| [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md) | 77.7 |
| [FileUpload.RejectedFileDeleteTrigger](spark-ui-components-fileupload-rejectedfiledeletetrigger.md) | 77.7 |
| [CheckboxInput](spark-ui-components-checkboxinput.md) | 77.8 |
| [Popover.CloseButton](spark-ui-components-popover-closebutton.md) | 77.9 |
| [RatingStar](spark-ui-components-ratingstar.md) | 78.2 |
| [RatingDisplayStar](spark-ui-components-ratingdisplaystar.md) | 78.4 |
| [Avatar.Action](spark-ui-components-avatar-action.md) | 78.9 |
| [FileUpload.AcceptedFile](spark-ui-components-fileupload-acceptedfile.md) | 79.1 |
| [Combobox.ClearButton](spark-ui-components-combobox-clearbutton.md) | 79.5 |
| [FileUpload.RejectedFile](spark-ui-components-fileupload-rejectedfile.md) | 80.0 |
| [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md) | 81.2 |
| [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) | 81.5 |
| [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md) | 81.7 |
| [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) | 81.7 |
| [Tabs.List](spark-ui-components-tabs-list.md) | 82.7 |
| [Menu.SubmenuTrigger](spark-ui-components-menu-submenutrigger.md) | 83.0 |
| [InputGroup.ClearButton](spark-ui-components-inputgroup-clearbutton.md) | 83.5 |
| [Menu.LinkItem](spark-ui-components-menu-linkitem.md) | 84.7 |
| [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md) | 85.1 |
| [Menu.RadioItem](spark-ui-components-menu-radioitem.md) | 85.1 |

## How it compares

```mermaid
quadrantChart
    title Icon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Icon: [0.93, 0.50] radius: 8, color: #1a7f37
    AccessibleIcon: [0.82, 0.43]
    Carousel.Controls: [0.60, 0.63]
    Avatar.Placeholder: [0.43, 0.47]
    Carousel.Slides: [0.38, 0.58]
    NzListItemMetaAvatar: [0.31, 0.14]
    UploadFileList: [0.22, 0.10]
    Skeleton.Node: [0.12, 0.46]
    ScrollingList.Controls: [0.08, 0.72]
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
| 0.17 | 1 | [ScrollingList.Controls](spark-ui-components-scrollinglist-controls.md) |
| 0.17 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.17 | 1 | [CircularMeter.Content](spark-ui-components-circularmeter-content.md) |
| 0.18 | 2 | [AnimatedButtons](spark-animatedbuttons.md), [Carousel.Viewport](spark-ui-components-carousel-viewport.md) |
| 0.18 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.18 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.18 | 1 | [PurePanel](../ant-design-ant-design/antd-components-message-purepanel-purepanel.md) |
| 0.18 | 1 | [Carousel.PagePicker](spark-ui-components-carousel-pagepicker.md) |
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
| 0.20 | 1 | [Row](../tusen-ai-naive-ui/naive-ui-row.md) |
| 0.20 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.20 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.20 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.20 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.20 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.20 | 1 | [Skeleton.Avatar](../ant-design-ant-design/antd-skeleton-avatar.md) |
| 0.20 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/icon/Icon.tsx`
- Read on 2026-12-02
- Fingerprint `7a4ce70c9b33`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
