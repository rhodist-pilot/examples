---
name: WaDivider
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/divider/divider.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 80.16
findings:
  - changelog
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - no known vulnerabilities
  - semantic elements
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# WaDivider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaDivider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaDivider"]{0.8000, 1.0000, 1.0000, 0.5000, 0.7400, 0.1667, 0.9167, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaDivider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaDivider: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuSeparator: [0.61, 0.34]
    DropdownMenuSeparator: [0.61, 0.36]
    Menu.Separator: [0.61, 0.37]
    MenubarSeparator: [0.61, 0.33]
    MenuSeparator: [0.61, 0.18]
    Separator: [0.61, 0.57]
    ToolbarSeparator: [0.61, 0.50]
    Divider: [0.60, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenuseparator.md) | @radix-ui/react-context-menu | React | 70.7 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has room for content in a separator. Only ContextMenuSeparator has a separator that can show content. |
| [DropdownMenuSeparator](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenuseparator.md) | @radix-ui/react-dropdown-menu | React | 71.9 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has room for content in a separator. Only DropdownMenuSeparator has a separator that can show content. |
| [Menu.Separator](../rhodist-pilot-spark-web/spark-ui-components-menu-separator.md) | @spark-ui/components | React | 72.4 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has room for content in a separator. Only Menu.Separator has a separator that can show content. |
| [MenubarSeparator](../rhodist-pilot-primitives/radix-ui-react-menubar-menubarseparator.md) | @radix-ui/react-menubar | React | 69.8 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has room for content in a separator. Only MenubarSeparator has a separator that can show content. |
| [MenuSeparator](../rhodist-pilot-primitives/radix-ui-react-menu-menuseparator.md) | @radix-ui/react-menu | React | 60.7 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has room for content in a separator. Only MenuSeparator has a separator that can show content. |
| [Separator](../mui-base-ui/base-ui-react-separator.md) | @base-ui/react | React | 84.3 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has room for content in a separator. Only Separator has a separator that can show content. |
| [ToolbarSeparator](../mui-base-ui/base-ui-react-toolbarseparator.md) | @base-ui/react | React | 80.3 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has room for content in a separator. Only ToolbarSeparator has a separator that can show content. |
| [Divider](../rhodist-pilot-spark-web/spark-ui-components-divider.md) | @spark-ui/components | React | 83.9 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has room for content in a separator. Only Divider has a separator that can show content, and has room for content. |
