---
name: CdkDialogContainer
repository: angular/components
source: fesm2022/dialog.mjs
framework: Angular
written or installed: installed
owner: none
score: 70.85
findings:
  - component description
  - composed content
  - error containment
  - import hygiene
  - loading state handling
  - semantic elements
  - simple functions
  - small files
very similar components: none
component version: 22.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CdkDialogContainer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CdkDialogContainer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["CdkDialogContainer"]{0.5000, 1.0000, 1.0000, 0.0000, 1.0000, 0.7517, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **File size.** The component is 714 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 269.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 37.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CdkDialogContainer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CdkDialogContainer: [0.93, 0.50] radius: 8, color: #1a7f37
    Dialog: [0.29, 0.53]
    DialogContent: [0.25, 0.46]
    SlideOver: [0.24, 0.32]
    CheckboxGroup: [0.15, 0.71]
    A11yCheckbox: [0.15, 0.23]
    Drawer: [0.13, 0.41]
    NavigationMenu: [0.13, 0.62]
    SelectGroup: [0.13, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Dialog](../rhodist-pilot-headlessui/headlessui-vue-dialog.md) | @headlessui/vue | Vue | 72.9 | Both can hold focus until dismissed, carry a description, appear elsewhere on the page and carry a label. | Only this one can take focus. Not found in either: what it is for. |
| [DialogContent](../rhodist-pilot-bits-ui/bits-ui-dialogcontent.md) | bits-ui | Svelte | 68.5 | Both can hold focus until dismissed, carry a description, take focus and carry a label. | Only this one can appear elsewhere on the page. Only DialogContent can appear only sometimes. Not found in either: what it is for. |
| [SlideOver](../rhodist-pilot-headlessui/playground-vue-slideover.md) | playground-vue | Vue | 59.9 | Both can hold focus until dismissed, carry a description, appear elsewhere on the page and carry a label. | Only this one can take focus. Only SlideOver has a button that can be pressed, and has text in a button. Not found in either: what it is for. |
| [CheckboxGroup](../rhodist-pilot-spark-web/spark-ui-components-checkboxgroup.md) | @spark-ui/components | React | 83.2 | Both can carry a description, carry a label and show content. | Only this one can hold focus until dismissed, appear elsewhere on the page and take focus. Only CheckboxGroup has room for content in a group. Not found in this one: what it is for. |
| [A11yCheckbox](../rhodist-pilot-spark-web/spark-a11ycheckbox.md) | spark | React | 54.6 | Both can carry a description, carry a label and show content. | Only this one can hold focus until dismissed, appear elsewhere on the page and take focus. Only A11yCheckbox has a group in a region, text in a group and text in a region. Not found in this one: what it is for. |
| [Drawer](../rhodist-pilot-naive-ui/naive-ui-drawer.md) | naive-ui | Vue | 65.7 | Both can hold focus until dismissed, appear elsewhere on the page, take focus and show content. | Only this one can carry a description and carry a label. Only Drawer can scroll, react to focus and react to hover. Not found in this one: what it is for. |
| [NavigationMenu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenu.md) | @radix-ui/react-navigation-menu | React | 78.2 | Both can appear elsewhere on the page, carry a label and show content. | Only this one can hold focus until dismissed, carry a description and take focus. Not found in this one: what it is for. |
| [SelectGroup](../rhodist-pilot-primitives/radix-ui-react-select-selectgroup.md) | @radix-ui/react-select | React | 71.1 | Both can appear elsewhere on the page, carry a label and show content. | Only this one can hold focus until dismissed, carry a description and take focus. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
