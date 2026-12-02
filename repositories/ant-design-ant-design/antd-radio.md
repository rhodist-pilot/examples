---
component: ant-design/ant-design#components/radio/radio.tsx:Radio
name: Radio
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 77.83
dimensions:
  accessibility: 0.6667
  api-design: 1
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2
  i18n: 0.6667
  performance: 0.5
  resilience: null
  security: 1
  testing: 0.9077
  token-compliance: 1
  versioning: 1
findings: 9
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - keyboard-operability
  - style-overrides
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/checkbox/Checkbox.tsx:Checkbox
  - ant-design/antd-token-previewer#es/ThemeEditor.js:ThemeEditor
  - leboncoin/spark-web#packages/components/src/toast/Toast.tsx:Toast
  - react-component/upload#es/AjaxUploader.js:AjaxUploader
  - radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuSub
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: de98f0e2245c
---

# Radio

[← all components](../../README.md) · 77.8 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Radio
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Radio"]{0.667, 1.000, 1.000, 0.200, 0.908, 0.500, 1.000, 1.000, 0.667, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 3 | 67%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 20%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 91% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 67% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 2 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Wave
└─ label           text from computed
   ├─ RcCheckbox
   └─ span         text from prop  ·  when isReactRenderable(…) is true
      └─ children  text from prop  ·  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **label** — Responds to pointer input but not to the keyboard.
- (!) **RcCheckbox** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RcCheckbox | `@rc-component/checkbox` | _not audited_ |
| [Wave](../tusen-ai-naive-ui/naive-ui-wave.md) | `../_util/wave` | 69.6 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [RadioButton](antd-radiobutton.md) | 72.0 |

## How it compares

```mermaid
quadrantChart
    title Radio
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Radio: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox: [0.82, 0.39]
    ThemeEditor: [0.61, 0.19]
    Toast: [0.25, 0.24]
    AjaxUploader: [0.17, 0.21]
    MenuSub: [0.10, 0.10]
    Group: [0.09, 0.28]
    DocsPager: [0.08, 0.18]
    Menu: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [Checkbox](antd-checkbox.md) |
| 0.25 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.29 | 1 | [Toast](../leboncoin-spark-web/spark-ui-components-toast.md) |
| 0.30 | 1 | [AjaxUploader](../react-component-upload/rc-component-upload-ajaxuploader.md) |
| 0.30 | 1 | [MenuSub](../radix-ui-primitives/radix-ui-react-menu-menusub.md) |
| 0.30 | 1 | [Group](../framer-motion/framer-motion-group.md) |
| 0.30 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.30 | 1 | [Menu](../radix-ui-primitives/radix-ui-react-menu-menu.md) |
| 0.31 | 3 | [ContextMenu](../radix-ui-primitives/radix-ui-react-context-menu-contextmenu.md), [DropdownMenu](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenu.md), [HoverCard](../radix-ui-primitives/radix-ui-react-hover-card-hovercard.md) |
| 0.31 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.31 | 1 | [Item](../framer-motion/framer-motion-item.md) |
| 0.31 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.31 | 3 | [ContextMenuSub](../radix-ui-primitives/radix-ui-react-context-menu-contextmenusub.md), [DropdownMenuSub](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenusub.md), [MenubarSub](../radix-ui-primitives/radix-ui-react-menubar-menubarsub.md) |
| 0.31 | 1 | [PanelPicker](antd-panelpicker.md) |
| 0.31 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.31 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.31 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.31 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.31 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.31 | 1 | [Tooltip](../radix-ui-primitives/radix-ui-react-tooltip-tooltip.md) |
| 0.31 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multiple-elements-home.md) |
| 0.32 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.32 | 1 | [OneTimePasswordField](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfield.md) |
| 0.32 | 1 | [A11yButton](../leboncoin-spark-web/spark-a11ybutton.md) |
| 0.32 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.32 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.32 | 1 | [NzPopconfirm](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzpopconfirm.md) |
| 0.32 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accordion-page-page.md) |
| 0.32 | 2 | [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md), [RatingDisplayProvider](../leboncoin-spark-web/spark-ui-components-ratingdisplayprovider.md) |
| 0.32 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.32 | 1 | [Form](../ant-design-compatible/ant-design-compatible-form.md) |
| 0.32 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.32 | 1 | [DialogDemo](../huntabyte-bits-ui/docs-dialogdemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/radio/radio.tsx`
- Read on 2026-12-02
- Fingerprint `de98f0e2245c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
