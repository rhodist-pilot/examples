---
name: MenuPopupPlain
repository: mui/base-ui
source: menu/popup/MenuPopup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 63.98
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input documentation
  - required input defaults
  - semantic elements
  - simple functions
  - typed inputs
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MenuPopupPlain

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuPopupPlain
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuPopupPlain"]{0.5000, 1.0000, 0.5000, 0.0000, 0.8572, 0.6917, 1.0000, 0.1667, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, style, finalFocus, id, initialFocus. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'render', 'className', 'style', 'id', 'initialFocus', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: render, className, style, finalFocus, id, initialFocus. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 28. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 4 errors. This does not affect the score. _Effort: medium._
  - `MenuPopup.mjs:25`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MenuPopup.mjs:26`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MenuPopup.mjs:27`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.
  - `MenuPopup.mjs:29`: Variable 'idProp' is declared but never used. Unused variables should start with a '\_'.

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 90452 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11450 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FloatingFocusManager"] --> c["MenuPopupPlain"]
  c --> u0["MenuFilterPopup"]
```

**Components built on MenuPopupPlain**

- [MenuFilterPopup](base-ui-react-menufilterpopup.md)

## Similarity

```mermaid
quadrantChart
    title MenuPopupPlain
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuPopupPlain: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuFilterPopup: [0.28, 0.79]
    TabNavList: [0.22, 0.58]
    TabsList: [0.16, 0.75]
    Toolbar: [0.16, 0.76]
    TabList: [0.15, 0.47]
    MenuList: [0.14, 0.91]
    WaTabGroup: [0.14, 0.69]
    ContextMenuSeparator: [0.13, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuFilterPopup](base-ui-react-menufilterpopup.md) | @base-ui/react | React | 81.4 | Both can run in a set direction, react to focus, respond to keys and carry a label. | Not found in this one: what it is for. |
| [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) | @rc-component/tabs | React | 68.5 | Both can run in a set direction, respond to keys, carry a label and show content. | Only this one can react to focus. Only TabNavList can appear only sometimes, has a button that can be pressed, and has a button in a tab list. Not found in this one: what it is for. |
| [TabsList](../rhodist-pilot-primitives/radix-ui-react-tabs-tabslist.md) | @radix-ui/react-tabs | React | 78.8 | Both can run in a set direction, react to focus and show content. | Only this one can respond to keys and carry a label. Only TabsList can take focus and be pressed. Not found in this one: what it is for. |
| [Toolbar](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbar.md) | @radix-ui/react-toolbar | React | 79.4 | Both can run in a set direction, react to focus and show content. | Only this one can respond to keys and carry a label. Only Toolbar can take focus and be pressed. Not found in this one: what it is for. |
| [TabList](../rhodist-pilot-acme-design-system/acme-react-tablist.md) | @acme/react | React | 62.1 | Both can respond to keys, carry a label and show content. | Only this one can run in a set direction and react to focus. Only TabList has room for content in a tab list. Not found in this one: what it is for. |
| [MenuList](base-ui-react-menulist.md) | @base-ui/react | React | 88.3 | Both can run in a set direction, carry a label and show content. | Only this one can react to focus and respond to keys. Only MenuList has a menu that can take focus. Not found in this one: what it is for. |
| [WaTabGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-watabgroup.md) | @awesome.me/webawesome | Lit | 75.4 | Both can react to focus, respond to keys and show content. | Only this one can run in a set direction and carry a label. Only WaTabGroup can be pressed and appear only sometimes, and has room for content in a tab list. Not found in either: what it is for. |
| [ContextMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuseparator.md) | @radix-ui/react-context-menu | React | 70.7 | Both can run in a set direction and show content. | Only this one can react to focus, respond to keys and carry a label. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
