# Since the last report

[← the audit](README.md)

8140 components are in both reports: 713 scored higher and 5602 lower. 19 more are other versions or copies of components counted here, and are not compared on their own. The average score went from 64.5 to 63.7.

## Scores

A contract change moved 6283 scores and changes to the components, or to how Rhodist reads them, moved 32 scores. Rhodist was also updated since the last report, and a new version can read a component differently even when its code has not changed, so a score credited to a component may have moved because of Rhodist.

**Largest falls**

| Component | Repository | Before | After | Moved by |
| :--- | :--- | ---: | ---: | :--- |
| [Home](repositories/tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md) | tailwindlabs/headlessui | 56.5 | 50.6 | contract |
| [Home](repositories/tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md) | tailwindlabs/headlessui | 56.5 | 50.6 | contract |
| [Home](repositories/tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) | tailwindlabs/headlessui | 56.5 | 50.6 | contract |
| [Home](repositories/tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) | tailwindlabs/headlessui | 53.1 | 47.2 | contract |
| [ExampleMenu](repositories/tailwindlabs-headlessui/playground-react-examplemenu.md) | tailwindlabs/headlessui | 53.6 | 48.1 | contract |
| [Home](repositories/tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) | tailwindlabs/headlessui | 53.6 | 48.1 | contract |
| [KeyCaster](repositories/tailwindlabs-headlessui/playground-vue-keycaster.md) | tailwindlabs/headlessui | 67.4 | 62.2 | contract |
| [MyCustomElement](repositories/tailwindlabs-headlessui/playground-react-mycustomelement.md) | tailwindlabs/headlessui | 64.8 | 59.6 | contract |
| [Home](repositories/tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) | tailwindlabs/headlessui | 54.7 | 49.8 | contract |
| [Home](repositories/tailwindlabs-headlessui/playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) | tailwindlabs/headlessui | 54.7 | 49.8 | contract |

**Largest rises**

| Component | Repository | Before | After | Moved by |
| :--- | :--- | ---: | ---: | :--- |
| [SvgCustomizable](repositories/huntabyte-bits-ui/docs-svgcustomizable.md) | huntabyte/bits-ui | 57.0 | 61.2 | contract |
| [SvgAccessibleDark](repositories/huntabyte-bits-ui/docs-svgaccessibledark.md) | huntabyte/bits-ui | 56.7 | 60.8 | contract |
| [SvgAccessible](repositories/huntabyte-bits-ui/docs-svgaccessible.md) | huntabyte/bits-ui | 56.7 | 60.7 | contract |
| [SvgConsistent](repositories/huntabyte-bits-ui/docs-svgconsistent.md) | huntabyte/bits-ui | 56.4 | 60.4 | contract |
| [Item](repositories/framer-motion/framer-motion-item.md) | framer/motion | 64.4 | 68.2 | contract |
| [CompositeItem](repositories/floating-ui-floating-ui/floating-ui-react-compositeitem.md) | floating-ui/floating-ui | 53.0 | 56.7 | contract |
| [DirectiveTestHost](repositories/angular-angular/angular-core-directivetesthost.md) | angular/angular | 53.1 | 56.7 | contract |
| [FloatingOverlay](repositories/floating-ui-floating-ui/floating-ui-react-floatingoverlay.md) | floating-ui/floating-ui | 54.8 | 58.4 | contract |
| [Background](repositories/xyflow-xyflow/xyflow-react-background.md) | xyflow/xyflow | 50.5 | 54.0 | contract |
| [Panel](repositories/xyflow-xyflow/xyflow-react-panel.md) | xyflow/xyflow | 57.2 | 60.7 | contract |

## Dimensions

Each dimension's average, counting only the components it scored in both reports, so components that arrived or left do not change these numbers.

| Dimension | Last report | This report | Components |
| :--- | ---: | ---: | ---: |
| Testing | 16% | 16% | 8140 |
| Documentation | 18% | 18% | 8140 |
| Resilience & Error Handling | 20% | 20% | 5751 |
| Internationalization | 41% | 41% | 1697 |
| API Design | 55% | 55% | 8140 |
| Performance | 83% | 69% | 8140 |
| Accessibility | 71% | 71% | 4591 |
| Composition & Integration | 74% | 74% | 8140 |
| Versioning & Stability | 89% | 89% | 1587 |
| Code Quality | 96% | 96% | 8140 |
| Design Token Compliance | 97% | 97% | 8140 |
| Dependencies | 98% | 98% | 8140 |
| Security | 99% | 99% | 8140 |

## Findings

Each check whose results changed, counting only the components in both reports. "No longer failing" also includes components the check no longer applies to.

| Finding | Dimension | Failing before | Failing now | No longer failing | Newly failing |
| :--- | :--- | ---: | ---: | :--- | :--- |
| Bundle size | Performance | 649 | 0 | A, AccordionPanel, AlertDescription, AlertTitle, AnchorAdapter and 644 more | — |
| Dependency weight | Performance | 515 | 0 | A, A11yAccordion, A11yAlertDialog, A11yCollapsible, A11yCombobox and 510 more | — |
| Compressed bundle size | Performance | 313 | 0 | AnchorAdapter, AutoComplete, AvatarGroup, Background, Body and 308 more | — |
| Lint violations | Code Quality | 278 | 0 | AccordionHeader, AccordionItem, AccordionRoot, AccordionTrigger, Affix and 273 more | — |
| Labels from the page | Accessibility | 3096 | 3112 | — | CatalogTab, CheckboxSample, ChipInput, CloseIconButton, LabelledSlider and 11 more |

## The last report's closest pairs

When a pair is made more different, the two stop being each other's closest match. This shows where each now ranks among the other's closest matches. Distances are not compared, because they shift whenever components are added.

| Pair | Now |
| :--- | :--- |
| Button · Button | Still each other's closest match. |
| ClearPressResponder · FormFieldProvider | Still each other's closest match. |
| ClearPressResponder · RadioGroupProvider | RadioGroupProvider is ClearPressResponder's 2nd closest match, and ClearPressResponder is RadioGroupProvider's 1st closest match. |
| DirectiveTestHost · Src | Still each other's closest match. |
| CdkFooterRow · CdkHeaderRow | Still each other's closest match. |
| CdkFooterRow · CdkRow | CdkRow is CdkFooterRow's 2nd closest match, and CdkFooterRow is CdkRow's 1st closest match. |
| CdkHeaderRow · CdkRow | CdkRow is CdkHeaderRow's 2nd closest match, and CdkHeaderRow is CdkRow's 2nd closest match. |
| Icon · Icon | Still each other's closest match. |
| AccountBookFilled · AccountBookOutlined | Still each other's closest match. |
| AccountBookFilled · AccountBookTwoTone | AccountBookTwoTone is AccountBookFilled's 2nd closest match, and AccountBookFilled is AccountBookTwoTone's 1st closest match. |
