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
rhodist version: source-253f0ffe9790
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, size, intent. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
    CheckboxInput: [0.56, 0.49]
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
| [CheckboxInput](spark-ui-components-checkboxinput.md) | @spark-ui/components | React | 79.2 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Combobox.LeadingIcon](spark-ui-components-combobox-leadingicon.md) | @spark-ui/components | React | 81.0 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Dropdown.LeadingIcon](spark-ui-components-dropdown-leadingicon.md) | @spark-ui/components | React | 80.4 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItem](../rhodist-pilot-naive-ui/naive-ui-formitem.md) | naive-ui | Vue | 61.3 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemCol](../rhodist-pilot-naive-ui/naive-ui-formitemcol.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemGridItem](../rhodist-pilot-naive-ui/naive-ui-formitemgriditem.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemRow](../rhodist-pilot-naive-ui/naive-ui-formitemrow.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [InputGroup.LeadingIcon](spark-ui-components-inputgroup-leadingicon.md) | @spark-ui/components | React | 76.9 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
