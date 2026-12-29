---
name: Dialog.Portal
repository: rhodist-pilot/spark-web
source: packages/components/src/dialog/DialogPortal.tsx
framework: React
written or installed: written
owner: none
score: 67.61
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input documentation
  - required input defaults
  - small dependency tree
  - tree shakability
  - typed inputs
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Dialog.Portal

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dialog.Portal
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Dialog.Portal"]{1.0000, 0.2500, 0.5625, 0.7000, 0.1667, 0.9167, 0.8819, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: className. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 319.4 KB of code from outside its repository, mostly from @base-ui/react, @base-ui/utils, use-sync-external-store. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: className. Add a type to each one. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseDialog.Portal"] --> c["Dialog.Portal"]
  c --> u0["A11yDialog"]
  c --> u1["ComboboxWithinDialog"]
  c --> u2["DialogForm"]
  c --> u3["DropdownWithinDialog"]
```

**Components built on Dialog.Portal**

- [A11yDialog](spark-a11ydialog.md)
- [ComboboxWithinDialog](spark-comboboxwithindialog.md)
- [DialogForm](spark-dialogform.md)
- [DropdownWithinDialog](spark-dropdownwithindialog.md)

## Similarity

```mermaid
quadrantChart
    title Dialog.Portal
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dialog.Portal: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Portal: [0.71, 0.50]
    DialogPortal: [0.71, 0.86]
    Drawer.Portal: [0.71, 0.50]
    ComboboxPortal: [0.67, 0.85]
    FloatingPortal: [0.67, 0.56]
    Menu.Portal: [0.67, 0.69]
    MenuPortal: [0.67, 0.85]
    NavigationMenuPortal: [0.67, 0.85]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Portal](spark-ui-components-alertdialog-portal.md) | @spark-ui/components | React | 67.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) | @base-ui/react | React | 89.3 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [Drawer.Portal](spark-ui-components-drawer-portal.md) | @spark-ui/components | React | 67.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Not found in either: what it is for. |
| [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md) | @base-ui/react | React | 88.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Only ComboboxPortal has room for content. Not found in either: what it is for. |
| [FloatingPortal](../mui-base-ui/base-ui-react-floatingportal.md) | @base-ui/react | React | 71.0 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Only FloatingPortal has room for content. Not found in either: what it is for. |
| [Menu.Portal](spark-ui-components-menu-portal.md) | @spark-ui/components | React | 79.0 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Only Menu.Portal has room for content. Not found in either: what it is for. |
| [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md) | @base-ui/react | React | 88.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Only MenuPortal has room for content. Not found in either: what it is for. |
| [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md) | @base-ui/react | React | 88.6 | Both can appear elsewhere on the page, and have text that can control another part, take focus and be hidden. | Only NavigationMenuPortal has room for content. Not found in either: what it is for. |
