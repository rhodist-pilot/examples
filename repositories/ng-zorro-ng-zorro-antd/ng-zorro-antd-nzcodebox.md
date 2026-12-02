---
component: NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/codebox/codebox.component.ts:NzCodeBox
name: NzCodeBox
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 0.0.0-NOT-USED
score: 60.45
dimensions:
  accessibility: 0.3846
  api-design: 0.8376
  code-quality: 0.9375
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: 1
  performance: 0.9185
  resilience: 0.4167
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - link-name
  - loading-state-handling
  - semantic-elements
  - ssr-compatibility
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/component-meta/component-meta.component.ts:ComponentMeta
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/footer/footer-item.component.ts:FooterItem
  - NG-ZORRO/ng-zorro-antd#components/input/input-wrapper.component.ts:NzInputWrapper
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/app.component.ts:App
  - leboncoin/spark-web#packages/components/src/menu/MenuLinkItem.tsx:Menu.LinkItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 70277c74cbd6
---

# NzCodeBox

[← all components](../../README.md) · 60.5 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzCodeBox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["NzCodeBox"]{0.385, 1.000, 0.838, 0.071, 0.000, 0.918, 0.938, 1.000, 1.000, 0.417, 0.625, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 4 | 38%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 84% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 3 · 2 could not be checked | 92% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 42%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzTitle, nzVersion, nzHref, nzLink, nzId, nzIframeHeight, nzComponentName, nzSelector, nzGenerateCommand, nzIframe, nzIframeSource. |
| Link names | Accessibility | 0% | Every link has a name assistive technology can announce. | Give every link a name assistive technology can announce, one that says where it goes: visible text, a labeling attribute, or a labeling relationship. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Keyboard operability | Accessibility | 33% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 33% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

33 elements, nested 8 deep: 6 interactive, 4 shown only under a condition, and 3 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-code-box
├─ section
│  ├─ section
│  │  ├─ div                    when nzIframe is false or iframe is false  ·  2 styles, 2 hardcoded
│  │  │  └─ div
│  │  │     └─ ng-content       slot: demo
│  │  └─ div                    when nzIframe is true and iframe is true
│  │     └─ iframe              name "demo"
│  ├─ section
│  │  ├─ div
│  │  │  ├─ a                   text from prop
│  │  │  └─ a
│  │  │     └─ nz-icon
│  │  ├─ div
│  │  │  └─ ng-content          slot: intro
│  │  └─ div
│  │     ├─ nz-icon
│  │     ├─ nz-icon
│  │     ├─ nz-icon             when nzGenerateCommand is true
│  │     └─ span
│  │        ├─ nz-icon
│  │        │  └─ :svg:svg
│  │        │     └─ :svg:path
│  │        └─ nz-icon
│  │           └─ :svg:svg
│  │              └─ :svg:path
│  └─ section
│     └─ div
│        ├─ ng-content          slot: code
│        └─ nz-highlight
└─ div                          when nzVersion is true
   ├─ div                       text from prop
   └─ div
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-code-box** — Rhodist could not tell what kind of element \<nz-code-box> is.
- (~) **div** — 2 hardcoded style values that could come from design tokens.
- (~) **iframe** — Rhodist could not tell what kind of element \<iframe> is.
- (!) **a** — Interactive, with no accessible name.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **nz-icon** — Interactive, with no accessible name.
- (!) **nz-icon** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **nz-icon** — Interactive, with no accessible name.
- (!) **nz-icon** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **nz-icon** — Interactive, with no accessible name.
- (!) **nz-icon** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **span** — Interactive, with no accessible name.
- (!) **span** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **:svg:svg** — Rhodist could not tell what kind of element <:svg:svg> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **:svg:svg** — Rhodist could not tell what kind of element <:svg:svg> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **nz-highlight** — Rhodist could not tell what kind of element \<nz-highlight> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzCodeBox
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzCodeBox: [0.93, 0.50] radius: 8, color: #1a7f37
    ComponentMeta: [0.82, 0.39]
    FooterItem: [0.66, 0.63]
    NzInputWrapper: [0.47, 0.75]
    App: [0.40, 0.43]
    Menu.LinkItem: [0.30, 0.90]
    UploadFile: [0.22, 0.44]
    NzAnchorLink: [0.08, 0.76]
    ThemeEditor: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [ComponentMeta](ng-zorro-antd-componentmeta.md) |
| 0.40 | 1 | [FooterItem](ng-zorro-antd-footeritem.md) |
| 0.40 | 1 | [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) |
| 0.41 | 1 | [App](ng-zorro-antd-app.md) |
| 0.41 | 1 | [Menu.LinkItem](../leboncoin-spark-web/spark-ui-components-menu-linkitem.md) |
| 0.42 | 1 | [UploadFile](../tusen-ai-naive-ui/naive-ui-uploadfile.md) |
| 0.42 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.42 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.43 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.44 | 1 | [Navigation](ng-zorro-antd-navigation.md) |
| 0.44 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.45 | 1 | [WaPage](../shoelace-style-webawesome/awesome-me-webawesome-wapage.md) |
| 0.45 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.45 | 1 | [NzMenuItem](ng-zorro-antd-nzmenuitem.md) |
| 0.46 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.46 | 1 | [A11yDrawer](../leboncoin-spark-web/spark-a11ydrawer.md) |
| 0.46 | 1 | [Header](ng-zorro-antd-header.md) |
| 0.46 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.46 | 2 | [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md), [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackpreview.md) |
| 0.46 | 1 | [DialogDemoCustom](../huntabyte-bits-ui/docs-dialogdemocustom.md) |
| 0.46 | 1 | [A11yPopover](../leboncoin-spark-web/spark-a11ypopover.md) |
| 0.46 | 1 | [GithubButton](ng-zorro-antd-githubbutton.md) |
| 0.46 | 1 | [Link](../tusen-ai-naive-ui/naive-ui-link.md) |
| 0.46 | 2 | [ButtonSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonslottable.md), [ButtonSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonslottable.md) |
| 0.47 | 1 | [NzTreeNodeTitle](ng-zorro-antd-nztreenodetitle.md) |
| 0.47 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.47 | 1 | [A11yCard](../leboncoin-spark-web/spark-a11ycard.md) |
| 0.47 | 1 | [MenuWithTransitionAndPopper](../tailwindlabs-headlessui/playground-vue-menuwithtransitionandpopper.md) |
| 0.47 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.47 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.47 | 1 | [CircularMeter.Track](../leboncoin-spark-web/spark-ui-components-circularmeter-track.md) |
| 0.47 | 1 | [Footer](ng-zorro-antd-footer.md) |
| 0.47 | 1 | [VirtualExample](../tailwindlabs-headlessui/playground-vue-virtualexample.md) |
| 0.47 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.47 | 1 | [AccordionDemoCheckoutSteps](../huntabyte-bits-ui/docs-accordiondemocheckoutsteps.md) |
| 0.47 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.47 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scripts/site/doc/app/codebox/codebox.component.ts`
- Read on 2026-12-02
- Fingerprint `70277c74cbd6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
