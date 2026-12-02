---
component: NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/app.component.ts:App
name: App
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 0.0.0-NOT-USED
score: 55.95
dimensions:
  accessibility: 0.3333
  api-design: 1
  code-quality: 0.8683
  composition: 0.375
  dependencies: 1
  documentation: 0.1
  i18n: null
  performance: 0.8416
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - keyboard-operability
  - loading-state-handling
  - semantic-elements
  - ssr-compatibility
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - codesandbox/sandpack#dist/index.mjs:SandpackConsole
  - codesandbox/sandpack#dist/unstyled/index.mjs:SandpackConsole
  - tailwindlabs/headlessui#playgrounds/vue/src/components/dialog/slide-over.vue:SlideOver
  - ant-design/antd-token-previewer#es/ThemeEditor.js:ThemeEditor
  - codesandbox/sandpack#dist/index.mjs:SandpackPreview
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: dd2f7f933b30
---

# App

[← all components](../../README.md) · 56.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title App
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["App"]{0.333, 1.000, 1.000, 0.100, 0.000, 0.842, 0.868, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 84% |
| Code Quality | 0.08 | 70% | 6 of 7 | 87% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 19 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

26 elements, nested 8 deep: 2 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
app-root
├─ app-nav-progress-bar
├─ div
│  └─ div
│     ├─ app-header
│     └─ div
│        ├─ div
│        │  ├─ div                       when app.isMobile is false
│        │  │  └─ nz-affix
│        │  │     └─ section
│        │  └─ div
│        │     ├─ router-outlet
│        │     └─ app-contributors-list
│        └─ div
│           └─ div
│              ├─ app-fixed-widgets
│              ├─ app-nav-bottom
│              └─ app-footer
├─ div                                   when app.isMobile is true
│  └─ div
│     ├─ div
│     └─ div
│        ├─ div
│        └─ div
│           └─ span
└─ app-side                              conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **app-root** — Rhodist could not tell what kind of element \<app-root> is.
- (~) **app-nav-progress-bar** — Rhodist could not tell what kind of element \<app-nav-progress-bar> is.
- (~) **app-header** — Rhodist could not tell what kind of element \<app-header> is.
- (~) **nz-affix** — Rhodist could not tell what kind of element \<nz-affix> is.
- (~) **router-outlet** — Rhodist could not tell what kind of element \<router-outlet> is.
- (~) **app-contributors-list** — Rhodist could not tell what kind of element \<app-contributors-list> is.
- (~) **app-fixed-widgets** — Rhodist could not tell what kind of element \<app-fixed-widgets> is.
- (~) **app-nav-bottom** — Rhodist could not tell what kind of element \<app-nav-bottom> is.
- (~) **app-footer** — Rhodist could not tell what kind of element \<app-footer> is.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (~) **app-side** — Rhodist could not tell what kind of element \<app-side> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title App
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    App: [0.93, 0.50] radius: 8, color: #1a7f37
    SandpackConsole · codesandbox/sandpack-react +1 tied: [0.82, 0.25]
    SlideOver: [0.56, 0.90]
    ThemeEditor: [0.41, 0.67]
    SandpackPreview · codesandbox/sandpack-react +1 tied: [0.40, 0.47]
    NavBottom: [0.28, 0.84]
    UploadFile: [0.27, 0.53]
    A11yTextarea: [0.15, 0.54]
    A11yPopover: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.28 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.29 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.29 | 2 | [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md), [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackpreview.md) |
| 0.30 | 1 | [NavBottom](ng-zorro-antd-navbottom.md) |
| 0.30 | 1 | [UploadFile](../tusen-ai-naive-ui/naive-ui-uploadfile.md) |
| 0.31 | 1 | [A11yTextarea](../leboncoin-spark-web/spark-a11ytextarea.md) |
| 0.32 | 1 | [A11yPopover](../leboncoin-spark-web/spark-a11ypopover.md) |
| 0.32 | 1 | [A11yButton](../leboncoin-spark-web/spark-a11ybutton.md) |
| 0.32 | 1 | [A11yDrawer](../leboncoin-spark-web/spark-a11ydrawer.md) |
| 0.32 | 1 | [A11yBadge](../leboncoin-spark-web/spark-a11ybadge.md) |
| 0.32 | 1 | [GithubButton](ng-zorro-antd-githubbutton.md) |
| 0.32 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.33 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.33 | 1 | [ToolbarDemo](../huntabyte-bits-ui/docs-toolbardemo.md) |
| 0.33 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.33 | 1 | [Card](../tusen-ai-naive-ui/naive-ui-card.md) |
| 0.33 | 1 | [Toc](../huntabyte-bits-ui/docs-toc.md) |
| 0.33 | 1 | [A11yProgress](../leboncoin-spark-web/spark-a11yprogress.md) |
| 0.33 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.33 | 1 | [NzGraphMinimap](ng-zorro-antd-nzgraphminimap.md) |
| 0.33 | 1 | [Menu.LinkItem](../leboncoin-spark-web/spark-ui-components-menu-linkitem.md) |
| 0.33 | 1 | [NzEmptyDefault](ng-zorro-antd-nzemptydefault.md) |
| 0.34 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.34 | 1 | [Marquee](../tusen-ai-naive-ui/naive-ui-marquee.md) |
| 0.34 | 1 | [SiteHeader](../huntabyte-bits-ui/docs-siteheader.md) |
| 0.34 | 1 | [TreeNode](../tusen-ai-naive-ui/naive-ui-treenode.md) |
| 0.34 | 1 | [DialogDemo](../huntabyte-bits-ui/docs-dialogdemo.md) |
| 0.34 | 1 | [Layout](../tailwindlabs-headlessui/playground-vue-layout.md) |
| 0.34 | 1 | [Tab](../tusen-ai-naive-ui/naive-ui-tab.md) |
| 0.34 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.34 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.34 | 1 | [Daterange](../tusen-ai-naive-ui/naive-ui-daterange.md) |
| 0.34 | 1 | [Monthrange](../tusen-ai-naive-ui/naive-ui-monthrange.md) |
| 0.34 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.34 | 1 | [Datetime](../tusen-ai-naive-ui/naive-ui-datetime.md) |
| 0.34 | 1 | [A11yInput](../leboncoin-spark-web/spark-a11yinput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scripts/site/doc/app/app.component.ts`
- Read on 2026-12-02
- Fingerprint `dd2f7f933b30`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
