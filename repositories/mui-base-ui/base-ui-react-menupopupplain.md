---
name: MenuPopupPlain
repository: mui/base-ui
source: menu/popup/MenuPopup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 64.94
findings:
  - component description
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
rhodist version: source-253f0ffe9790
---

# MenuPopupPlain

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuPopupPlain
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MenuPopupPlain"]{0.5000, 1.0000, 0.5000, 0.0000, 0.8572, 0.6917, 1.0000, 0.1667, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: render, className, style, finalFocus, id, initialFocus. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: render, className, style, id, initialFocus. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: render, className, style, finalFocus, id, initialFocus. Add a type to each one. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 28 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 4 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `MenuPopup.mjs:25`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MenuPopup.mjs:26`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MenuPopup.mjs:27`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.
  - `MenuPopup.mjs:29`: Variable 'idProp' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 90.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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
    MenuFilterPopup: [0.28, 0.77]
    TabNavList: [0.22, 0.56]
    TabsList: [0.16, 0.74]
    Toolbar: [0.16, 0.75]
    TabList: [0.15, 0.45]
    MenuList: [0.14, 0.89]
    WaTabGroup: [0.14, 0.67]
    ContextMenuSeparator: [0.13, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuFilterPopup](base-ui-react-menufilterpopup.md) | @base-ui/react | React | 81.4 | Both can run in a set direction, react to focus, respond to keys and carry a label. | Not found in this one: what it is for. |
| [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) | @rc-component/tabs | React | 68.5 | Both can run in a set direction, respond to keys, carry a label and show content. | Only this one can react to focus. Only TabNavList can appear only sometimes, has a button that can be pressed, and has a button in a tab list. Not found in this one: what it is for. |
| [TabsList](../rhodist-pilot-primitives/radix-ui-react-tabs-tabslist.md) | @radix-ui/react-tabs | React | 79.6 | Both can run in a set direction, react to focus and show content. | Only this one can respond to keys and carry a label. Only TabsList can take focus and be pressed. Not found in this one: what it is for. |
| [Toolbar](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbar.md) | @radix-ui/react-toolbar | React | 80.2 | Both can run in a set direction, react to focus and show content. | Only this one can respond to keys and carry a label. Only Toolbar can take focus and be pressed. Not found in this one: what it is for. |
| [TabList](../rhodist-pilot-acme-design-system/acme-react-tablist.md) | @acme/react | React | 62.1 | Both can respond to keys, carry a label and show content. | Only this one can run in a set direction and react to focus. Only TabList has room for content in a tab list. Not found in this one: what it is for. |
| [MenuList](base-ui-react-menulist.md) | @base-ui/react | React | 88.3 | Both can run in a set direction, carry a label and show content. | Only this one can react to focus and respond to keys. Only MenuList has a menu that can take focus. Not found in this one: what it is for. |
| [WaTabGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-watabgroup.md) | @awesome.me/webawesome | Lit | 75.4 | Both can react to focus, respond to keys and show content. | Only this one can run in a set direction and carry a label. Only WaTabGroup can be pressed and appear only sometimes, and has room for content in a tab list. Not found in either: what it is for. |
| [ContextMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuseparator.md) | @radix-ui/react-context-menu | React | 70.7 | Both can run in a set direction and show content. | Only this one can react to focus, respond to keys and carry a label. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
