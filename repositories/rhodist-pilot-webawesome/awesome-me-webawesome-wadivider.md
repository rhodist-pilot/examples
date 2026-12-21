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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    MenuSeparator: [0.61, 0.16]
    Separator: [0.61, 0.55]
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
| [MenuSeparator](../rhodist-pilot-primitives/radix-ui-react-menu-menuseparator.md) | @radix-ui/react-menu | React | 59.9 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has room for content in a separator. Only MenuSeparator has a separator that can show content. |
| [Separator](../mui-base-ui/base-ui-react-separator.md) | @base-ui/react | React | 83.3 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has room for content in a separator. Only Separator has a separator that can show content. |
| [ToolbarSeparator](../mui-base-ui/base-ui-react-toolbarseparator.md) | @base-ui/react | React | 80.3 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has room for content in a separator. Only ToolbarSeparator has a separator that can show content. |
| [Divider](../rhodist-pilot-spark-web/spark-ui-components-divider.md) | @spark-ui/components | React | 83.9 | Both are separators. Both can show content, and have a separator that can run in a set direction. | Only this one has room for content in a separator. Only Divider has a separator that can show content, and has room for content. |
