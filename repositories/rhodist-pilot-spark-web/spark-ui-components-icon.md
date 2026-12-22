---
name: Icon
repository: rhodist-pilot/spark-web
source: packages/components/src/icon/Icon.tsx
framework: React
written or installed: written
owner: none
score: 79.73
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Icon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Icon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Icon"]{1.0000, 0.7500, 0.6625, 0.7000, 0.1667, 0.9167, 0.8819, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, size, intent. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["VisuallyHidden"] --> c["Icon"]
  c --> u0["A11yButton"]
  c --> u1["A11yCollapsible"]
  c --> u2["A11yIcon"]
  c --> u3["A11yIconButton"]
  c --> u4["A11yLinkBox"]
  c --> u5["A11yTabs"]
  c --> u6["A11yTextLink"]
  c --> u7["Accordion.ItemTrigger"]
  c --> u8["Avatar.Action"]
  c --> u9["Breadcrumb.Separator"]
  c --> u10["41 more"]
```

**Components built on Icon**

- [A11yButton](spark-a11ybutton.md)
- [A11yCollapsible](spark-a11ycollapsible.md)
- [A11yIcon](spark-a11yicon.md)
- [A11yIconButton](spark-a11yiconbutton.md)
- [A11yLinkBox](spark-a11ylinkbox.md)
- [A11yTabs](spark-a11ytabs.md)
- [A11yTextLink](spark-a11ytextlink.md)
- [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md)
- [Avatar.Action](spark-ui-components-avatar-action.md)
- [Breadcrumb.Separator](spark-ui-components-breadcrumb-separator.md)

<details>
<summary>41 more</summary>

- [Callout](spark-callout.md)
- [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md)
- [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md)
- [CheckboxInput](spark-ui-components-checkboxinput.md)
- [Combobox.ClearButton](spark-ui-components-combobox-clearbutton.md)
- [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md)
- [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md)
- [Combobox.LeadingIcon](spark-ui-components-combobox-leadingicon.md)
- [Combobox.SelectedItems](spark-ui-components-combobox-selecteditems.md)
- [ComponentDecisionGuide](spark-componentdecisionguide.md)
- [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md)
- [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md)
- [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md)
- [Dropdown.LeadingIcon](spark-ui-components-dropdown-leadingicon.md)
- [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md)
- [FileUpload.AcceptedFile](spark-ui-components-fileupload-acceptedfile.md)
- [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md)
- [FileUpload.RejectedFile](spark-ui-components-fileupload-rejectedfile.md)
- [FileUpload.RejectedFileDeleteTrigger](spark-ui-components-fileupload-rejectedfiledeletetrigger.md)
- [FormField.StateMessage](spark-ui-components-formfield-statemessage.md)
- [InputGroup.ClearButton](spark-ui-components-inputgroup-clearbutton.md)
- [InputIcon](spark-ui-components-inputicon.md)
- [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md)
- [Menu.LinkItem](spark-ui-components-menu-linkitem.md)
- [Menu.RadioItem](spark-ui-components-menu-radioitem.md)
- [Menu.SubmenuTrigger](spark-ui-components-menu-submenutrigger.md)
- [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md)
- [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md)
- [Pagination.NextTrigger](spark-ui-components-pagination-nexttrigger.md)
- [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md)
- [Popover.CloseButton](spark-ui-components-popover-closebutton.md)
- [ProgressTracker.StepIndicator](spark-ui-components-progresstracker-stepindicator.md)
- [RatingDisplayStar](spark-ui-components-ratingdisplaystar.md)
- [RatingStar](spark-ui-components-ratingstar.md)
- [ScrollingList.NextButton](spark-ui-components-scrollinglist-nextbutton.md)
- [ScrollingList.PrevButton](spark-ui-components-scrollinglist-prevbutton.md)
- [Select.LeadingIcon](spark-ui-components-select-leadingicon.md)
- [Select.Trigger](spark-ui-components-select-trigger.md)
- [TableColumnHeader](spark-ui-components-tablecolumnheader.md)
- [Tabs.List](spark-ui-components-tabs-list.md)
- [Toast](spark-ui-components-toast.md)

</details>

## Similarity

```mermaid
quadrantChart
    title Icon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Icon: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxInput: [0.56, 0.43]
    Combobox.LeadingIcon: [0.56, 0.52]
    Dropdown.LeadingIcon: [0.56, 0.51]
    FormItem: [0.56, 0.19]
    FormItemCol: [0.56, 0.36]
    FormItemGridItem: [0.56, 0.36]
    FormItemRow: [0.56, 0.36]
    InputGroup.LeadingIcon: [0.56, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxInput](spark-ui-components-checkboxinput.md) | @spark-ui/components | React | 75.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Combobox.LeadingIcon](spark-ui-components-combobox-leadingicon.md) | @spark-ui/components | React | 81.0 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Dropdown.LeadingIcon](spark-ui-components-dropdown-leadingicon.md) | @spark-ui/components | React | 80.4 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItem](../rhodist-pilot-naive-ui/naive-ui-formitem.md) | naive-ui | Vue | 61.3 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemCol](../rhodist-pilot-naive-ui/naive-ui-formitemcol.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemGridItem](../rhodist-pilot-naive-ui/naive-ui-formitemgriditem.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemRow](../rhodist-pilot-naive-ui/naive-ui-formitemrow.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [InputGroup.LeadingIcon](spark-ui-components-inputgroup-leadingicon.md) | @spark-ui/components | React | 76.9 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
