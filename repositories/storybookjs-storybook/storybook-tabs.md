---
name: Tabs
repository: storybookjs/storybook
source: dist/components/index.js
framework: React
written or installed: installed
owner: none
score: 66.12
findings:
  - component description
  - element access
  - empty state handling
  - few inputs
  - few runtime dependencies
  - few todos
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - loading state handling
  - no known vulnerabilities
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - style overrides
  - translatable text
very similar components: none
component version: 10.5.4
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Tabs

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tabs
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Tabs"]{1.0000, 1.0000, 0.6583, 0.0000, 0.5000, 0.4500, 0.8800, 0.6190, 0.5273, 0.2500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, id, tools, showToolsWhenEmpty, emptyState, selected, actions, backgroundColor, absolute, bordered, menuName. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 328 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 15586 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Import structure.** The code has 90 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 739 errors. Fix each one. This does not affect the score. _Effort: medium._

  <details>
  <summary>All 739</summary>

  - `index.js:98`: Prefer String#startsWith over a regex with a caret.
  - `index.js:674`: Expected expression to be used
  - `index.js:1137`: Expected expression to be used
  - `index.js:1155`: Identifier 'React7' is imported but never used.
  - `index.js:1159`: Expected expression to be used
  - `index.js:1171`: Expected expression to be used
  - `index.js:1189`: Expected expression to be used
  - `index.js:1216`: Variable 'Slottable' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:1224`: Expected expression to be used
  - `index.js:1280`: Expected expression to be used
  - `index.js:1283`: Expected expression to be used
  - `index.js:1286`: Expected expression to be used
  - `index.js:1300`: Identifier '$670gB$useLayoutEffect' is imported but never used.
  - `index.js:1300`: Identifier '$670gB$useMemo' is imported but never used.
  - `index.js:1313`: Expected expression to be used
  - `index.js:1324`: Expected expression to be used
  - `index.js:1339`: Parameter 'onStoreChange' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:1349`: Expected expression to be used
  - `index.js:1356`: Expected expression to be used
  - `index.js:1363`: Expected expression to be used
  - `index.js:1370`: Expected expression to be used
  - `index.js:1385`: Expected expression to be used
  - `index.js:1401`: Expected expression to be used
  - `index.js:1430`: Expected expression to be used
  - `index.js:1457`: Expected expression to be used
  - `index.js:1462`: Expected expression to be used
  - `index.js:1540`: Expected expression to be used
  - `index.js:1576`: Expected expression to be used
  - `index.js:1577`: Expected expression to be used
  - `index.js:1581`: Expected expression to be used
  - `index.js:1595`: Expected expression to be used
  - `index.js:1613`: Expected expression to be used
  - `index.js:1620`: Expected expression to be used
  - `index.js:1683`: Expected expression to be used
  - `index.js:1694`: Expected expression to be used
  - `index.js:1715`: Expected expression to be used
  - `index.js:1728`: Expected expression to be used
  - `index.js:1769`: Identifier '$g3jFn$react' is imported but never used.
  - `index.js:1769`: Identifier '$g3jFn$useMemo' is imported but never used.
  - `index.js:1788`: Expected expression to be used
  - `index.js:1804`: Expected expression to be used
  - `index.js:1811`: Expected expression to be used
  - `index.js:1831`: Expected expression to be used
  - `index.js:1845`: Expected expression to be used
  - `index.js:1856`: Expected expression to be used
  - `index.js:1858`: Expected expression to be used
  - `index.js:1861`: Expected expression to be used
  - `index.js:1865`: Expected expression to be used
  - `index.js:1870`: Identifier '$1rnCS$useRef' is imported but never used.
  - `index.js:1877`: Expected expression to be used
  - `index.js:1879`: Expected expression to be used
  - `index.js:1888`: Expected expression to be used
  - `index.js:1927`: Expected expression to be used
  - `index.js:1941`: Expected expression to be used
  - `index.js:1964`: Identifier '$9vW05$useEffect' is imported but never used.
  - `index.js:1964`: Identifier '$9vW05$useRef' is imported but never used.
  - `index.js:1970`: Expected expression to be used
  - `index.js:1973`: Expected expression to be used
  - `index.js:1989`: Expected expression to be used
  - `index.js:1994`: Expected expression to be used
  - `index.js:2011`: Expected expression to be used
  - `index.js:2034`: Expected expression to be used
  - `index.js:2058`: Identifier '$fuDHA$useEffect' is imported but never used.
  - `index.js:2058`: Identifier '$fuDHA$useState' is imported but never used.
  - `index.js:2059`: Variable '$5df64b3807dc15ee$var$visualViewport' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:2075`: Expected expression to be used
  - `index.js:2081`: Expected expression to be used
  - `index.js:2111`: Expected expression to be used
  - `index.js:2129`: Expected expression to be used
  - `index.js:2134`: Expected expression to be used
  - `index.js:2140`: Expected expression to be used
  - `index.js:2160`: Identifier '$jtQ6z$useRef' is imported but never used.
  - `index.js:2163`: Identifier '$8rM3G$useEffect' is imported but never used.
  - `index.js:2166`: Identifier '$hDRkU$useCallback' is imported but never used.
  - `index.js:2166`: Identifier '$hDRkU$useRef' is imported but never used.
  - `index.js:2169`: Identifier '$7FoZl$useRef' is imported but never used.
  - `index.js:2188`: Expected expression to be used
  - `index.js:2198`: Expected expression to be used
  - `index.js:2202`: Expected expression to be used
  - `index.js:2224`: Expected expression to be used
  - `index.js:2303`: Expected expression to be used
  - `index.js:2313`: Expected expression to be used
  - `index.js:2336`: Expected expression to be used
  - `index.js:2350`: Expected expression to be used
  - `index.js:2364`: Expected expression to be used
  - `index.js:2366`: Expected expression to be used
  - `index.js:2371`: Expected expression to be used
  - `index.js:2373`: Expected expression to be used
  - `index.js:2398`: Expected expression to be used
  - `index.js:2400`: Expected expression to be used
  - `index.js:2402`: Expected expression to be used
  - `index.js:2404`: Expected expression to be used
  - `index.js:2406`: Expected expression to be used
  - `index.js:2408`: Expected expression to be used
  - `index.js:2419`: Expected expression to be used
  - `index.js:2424`: Expected expression to be used
  - `index.js:2430`: Expected expression to be used
  - `index.js:2434`: Expected expression to be used
  - `index.js:2440`: Expected expression to be used
  - `index.js:2477`: Expected expression to be used
  - `index.js:2503`: Expected expression to be used
  - `index.js:2515`: Expected expression to be used
  - `index.js:2521`: Expected expression to be used
  - `index.js:2541`: Expected expression to be used
  - `index.js:2547`: Expected expression to be used
  - `index.js:2551`: Expected expression to be used
  - `index.js:2555`: Expected expression to be used
  - `index.js:2570`: Expected expression to be used
  - `index.js:2575`: Expected expression to be used
  - `index.js:2577`: Expected expression to be used
  - `index.js:2581`: Expected expression to be used
  - `index.js:2588`: Expected expression to be used
  - `index.js:2591`: Expected expression to be used
  - `index.js:2593`: Expected expression to be used
  - `index.js:2597`: Expected expression to be used
  - `index.js:2598`: Expected expression to be used
  - `index.js:2605`: Expected expression to be used
  - `index.js:2608`: Expected expression to be used
  - `index.js:2610`: Expected expression to be used
  - `index.js:2617`: Expected expression to be used
  - `index.js:2619`: Expected expression to be used
  - `index.js:2624`: Expected expression to be used
  - `index.js:2628`: Expected expression to be used
  - `index.js:2637`: Expected expression to be used
  - `index.js:2639`: Expected expression to be used
  - `index.js:2641`: Expected expression to be used
  - `index.js:2646`: Expected expression to be used
  - `index.js:2651`: Expected expression to be used
  - `index.js:2653`: Expected expression to be used
  - `index.js:2655`: Expected expression to be used
  - `index.js:2661`: Expected expression to be used
  - `index.js:2663`: Expected expression to be used
  - `index.js:2671`: Expected expression to be used
  - `index.js:2674`: Expected expression to be used
  - `index.js:2682`: Expected expression to be used
  - `index.js:2688`: Expected expression to be used
  - `index.js:2692`: Expected expression to be used
  - `index.js:2694`: Expected expression to be used
  - `index.js:2702`: Expected expression to be used
  - `index.js:2705`: Expected expression to be used
  - `index.js:2709`: Expected expression to be used
  - `index.js:2717`: Expected expression to be used
  - `index.js:2725`: Expected expression to be used
  - `index.js:2727`: Expected expression to be used
  - `index.js:2730`: Expected expression to be used
  - `index.js:2739`: Expected expression to be used
  - `index.js:2762`: Expected expression to be used
  - `index.js:2775`: Expected expression to be used
  - `index.js:2882`: Expected expression to be used
  - `index.js:2885`: Expected expression to be used
  - `index.js:2888`: Expected expression to be used
  - `index.js:2891`: Expected expression to be used
  - `index.js:2894`: Expected expression to be used
  - `index.js:2899`: Expected expression to be used
  - `index.js:2900`: Expected expression to be used
  - `index.js:2911`: Expected expression to be used
  - `index.js:2919`: Expected expression to be used
  - `index.js:2954`: Expected expression to be used
  - `index.js:2956`: Expected expression to be used
  - `index.js:2970`: Expected expression to be used
  - `index.js:2986`: Expected expression to be used
  - `index.js:3014`: Expected expression to be used
  - `index.js:3023`: Expected expression to be used
  - `index.js:3058`: Expected expression to be used
  - `index.js:3086`: Expected expression to be used
  - `index.js:3125`: Expected expression to be used
  - `index.js:3151`: Expected expression to be used
  - `index.js:3155`: Expected expression to be used
  - `index.js:3176`: Expected expression to be used
  - `index.js:3186`: Expected expression to be used
  - `index.js:3226`: Expected expression to be used
  - `index.js:3231`: Expected expression to be used
  - `index.js:3236`: Expected expression to be used
  - `index.js:3252`: Expected expression to be used
  - `index.js:3253`: Expected expression to be used
  - `index.js:3263`: Expected expression to be used
  - `index.js:3270`: Expected expression to be used
  - `index.js:3272`: Expected expression to be used
  - `index.js:3276`: Expected expression to be used
  - `index.js:3278`: Expected expression to be used
  - `index.js:3293`: Expected expression to be used
  - `index.js:3311`: Expected expression to be used
  - `index.js:3313`: Expected expression to be used
  - `index.js:3321`: Expected expression to be used
  - `index.js:3324`: Expected expression to be used
  - `index.js:3328`: Expected expression to be used
  - `index.js:3330`: Expected expression to be used
  - `index.js:3333`: Expected expression to be used
  - `index.js:3353`: Identifier '$5GN7j$useMemo' is imported but never used.
  - `index.js:3353`: Identifier '$5GN7j$useRef' is imported but never used.
  - `index.js:3356`: Identifier '$nrdL2$useCallback' is imported but never used.
  - `index.js:3369`: Expected expression to be used
  - `index.js:3379`: Expected expression to be used
  - `index.js:3391`: Expected expression to be used
  - `index.js:3485`: Expected expression to be used
  - `index.js:3488`: Expected expression to be used
  - `index.js:3499`: Variable '$44f671af83e7d9e0$export$746d02f47f4d381' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:3505`: Expected expression to be used
  - `index.js:3513`: Expected expression to be used
  - `index.js:3546`: Expected expression to be used
  - `index.js:3548`: Expected expression to be used
  - `index.js:3552`: Expected expression to be used
  - `index.js:3563`: Expected expression to be used
  - `index.js:3565`: Expected expression to be used
  - `index.js:3567`: Expected expression to be used
  - `index.js:3569`: Expected expression to be used
  - `index.js:3571`: Expected expression to be used
  - `index.js:3623`: Expected expression to be used
  - `index.js:3627`: Expected expression to be used
  - `index.js:3629`: Expected expression to be used
  - `index.js:3631`: Expected expression to be used
  - `index.js:3672`: Expected expression to be used
  - `index.js:3688`: Expected expression to be used
  - `index.js:3718`: Expected expression to be used
  - `index.js:3721`: Expected expression to be used
  - `index.js:3725`: Expected expression to be used
  - `index.js:3729`: Expected expression to be used
  - `index.js:3747`: Expected expression to be used
  - `index.js:3781`: Expected expression to be used
  - `index.js:3807`: Expected expression to be used
  - `index.js:3890`: Expected expression to be used
  - `index.js:3910`: Expected expression to be used
  - `index.js:3926`: Expected expression to be used
  - `index.js:3933`: Expected expression to be used
  - `index.js:3936`: Expected expression to be used
  - `index.js:3941`: Expected expression to be used
  - `index.js:3983`: Stateless functional components should not use `this`
  - `index.js:4003`: Expected expression to be used
  - `index.js:4009`: Expected expression to be used
  - `index.js:4013`: Expected expression to be used
  - `index.js:4116`: Expected expression to be used
  - `index.js:4119`: Expected expression to be used
  - `index.js:4122`: Expected expression to be used
  - `index.js:4125`: Expected expression to be used
  - `index.js:4262`: Expected expression to be used
  - `index.js:4265`: Expected expression to be used
  - `index.js:4277`: Expected expression to be used
  - `index.js:4281`: Expected expression to be used
  - `index.js:4285`: Expected expression to be used
  - `index.js:4302`: Expected expression to be used
  - `index.js:4305`: Expected expression to be used
  - `index.js:4308`: Expected expression to be used
  - `index.js:4365`: Expected expression to be used
  - `index.js:4373`: Expected expression to be used
  - `index.js:4375`: Expected expression to be used
  - `index.js:5803`: Expected expression to be used
  - `index.js:5809`: Expected expression to be used
  - `index.js:5831`: Expected expression to be used
  - `index.js:5845`: Expected expression to be used
  - `index.js:5922`: Expected expression to be used
  - `index.js:5932`: Expected expression to be used
  - `index.js:5940`: Expected expression to be used
  - `index.js:5940`: Stateless functional components should not use `this`
  - `index.js:5940`: Stateless functional components should not use `this`
  - `index.js:5940`: Stateless functional components should not use `this`
  - `index.js:5940`: Stateless functional components should not use `this`
  - `index.js:5940`: Stateless functional components should not use `this`
  - `index.js:5940`: Stateless functional components should not use `this`
  - `index.js:5959`: Expected expression to be used
  - `index.js:6073`: Expected expression to be used
  - `index.js:6159`: Expected expression to be used
  - `index.js:6197`: Expected expression to be used
  - `index.js:6244`: Expected expression to be used
  - `index.js:6290`: Expected expression to be used
  - `index.js:6296`: Expected expression to be used
  - `index.js:6306`: Expected expression to be used
  - `index.js:6317`: Expected expression to be used
  - `index.js:6321`: Expected expression to be used
  - `index.js:6357`: Expected expression to be used
  - `index.js:6413`: Expected expression to be used
  - `index.js:6414`: Expected expression to be used
  - `index.js:6418`: Expected expression to be used
  - `index.js:6430`: Expected expression to be used
  - `index.js:6479`: Expected expression to be used
  - `index.js:6508`: Expected expression to be used
  - `index.js:6519`: Expected expression to be used
  - `index.js:6543`: Expected expression to be used
  - `index.js:6556`: Expected expression to be used
  - `index.js:6646`: Variable 'IntlMessageFormat' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:6650`: Expected expression to be used
  - `index.js:6652`: Stateless functional components should not use `this`
  - `index.js:6656`: Stateless functional components should not use `this`
  - `index.js:6664`: Stateless functional components should not use `this`
  - `index.js:6666`: Stateless functional components should not use `this`
  - `index.js:6671`: Stateless functional components should not use `this`
  - `index.js:6673`: Stateless functional components should not use `this`
  - `index.js:6673`: Stateless functional components should not use `this`
  - `index.js:6674`: Stateless functional components should not use `this`
  - `index.js:6676`: Variable 'formatters' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:6677`: Stateless functional components should not use `this`
  - `index.js:6677`: Stateless functional components should not use `this`
  - `index.js:6679`: Stateless functional components should not use `this`
  - `index.js:6680`: Stateless functional components should not use `this`
  - `index.js:6682`: Expected expression to be used
  - `index.js:6682`: Stateless functional components should not use `this`
  - `index.js:6682`: Stateless functional components should not use `this`
  - `index.js:6682`: Stateless functional components should not use `this`
  - `index.js:6758`: Identifier '$eZWU1$useCallback' is imported but never used.
  - `index.js:6758`: Identifier '$eZWU1$useMemo' is imported but never used.
  - `index.js:6789`: Expected expression to be used
  - `index.js:6815`: Expected expression to be used
  - `index.js:6830`: Expected expression to be used
  - `index.js:6853`: Identifier '$l9VVR$useMemo' is imported but never used.
  - `index.js:6860`: Variable '$fae977aafc393c5c$var$requiredDurationGroups' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:6869`: Variable '$7c5f6fbf42389787$var$MONTH\_PARTS' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:6872`: Identifier '$6wxND$useMemo' is imported but never used.
  - `index.js:6957`: Expected expression to be used
  - `index.js:6992`: Variable '$6c7bd7858deea686$var$CURRENCY\_SIGN\_REGEX' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:7014`: Identifier '$21ck9$useCallback' is imported but never used.
  - `index.js:7014`: Identifier '$21ck9$useMemo' is imported but never used.
  - `index.js:7038`: Expected expression to be used
  - `index.js:7061`: Expected expression to be used
  - `index.js:7087`: Expected expression to be used
  - `index.js:7097`: Expected expression to be used
  - `index.js:7101`: Expected expression to be used
  - `index.js:7104`: Expected expression to be used
  - `index.js:7110`: Expected expression to be used
  - `index.js:7165`: Expected expression to be used
  - `index.js:7169`: Expected expression to be used
  - `index.js:7171`: Expected expression to be used
  - `index.js:7177`: Expected expression to be used
  - `index.js:7184`: Expected expression to be used
  - `index.js:7193`: Expected expression to be used
  - `index.js:7194`: Expected expression to be used
  - `index.js:7201`: Expected expression to be used
  - `index.js:7296`: Expected expression to be used
  - `index.js:7299`: Expected expression to be used
  - `index.js:7312`: Expected expression to be used
  - `index.js:7314`: Expected expression to be used
  - `index.js:7316`: Expected expression to be used
  - `index.js:7323`: Expected expression to be used
  - `index.js:7324`: Expected expression to be used
  - `index.js:7329`: Expected expression to be used
  - `index.js:7335`: Expected expression to be used
  - `index.js:7393`: Expected expression to be used
  - `index.js:7405`: Expected expression to be used
  - `index.js:7408`: Expected expression to be used
  - `index.js:7426`: Expected expression to be used
  - `index.js:7430`: Expected expression to be used
  - `index.js:7433`: Expected expression to be used
  - `index.js:7457`: Expected expression to be used
  - `index.js:7461`: Expected expression to be used
  - `index.js:7508`: Expected expression to be used
  - `index.js:7531`: Expected expression to be used
  - `index.js:7580`: Expected expression to be used
  - `index.js:7597`: Expected expression to be used
  - `index.js:7607`: Expected expression to be used
  - `index.js:7609`: Expected expression to be used
  - `index.js:7623`: Expected expression to be used
  - `index.js:7629`: Expected expression to be used
  - `index.js:7632`: Expected expression to be used
  - `index.js:7635`: Expected expression to be used
  - `index.js:7646`: Expected expression to be used
  - `index.js:7651`: Expected expression to be used
  - `index.js:7670`: Identifier '$hAmeg$react' is imported but never used.
  - `index.js:7706`: Expected expression to be used
  - `index.js:7709`: Expected expression to be used
  - `index.js:7717`: Expected expression to be used
  - `index.js:7738`: Expected expression to be used
  - `index.js:7745`: Expected expression to be used
  - `index.js:7747`: Expected expression to be used
  - `index.js:7749`: Expected expression to be used
  - `index.js:7751`: Expected expression to be used
  - `index.js:7761`: Expected expression to be used
  - `index.js:7764`: Expected expression to be used
  - `index.js:7782`: Expected expression to be used
  - `index.js:7785`: Expected expression to be used
  - `index.js:7807`: Expected expression to be used
  - `index.js:7821`: Expected expression to be used
  - `index.js:7823`: Expected expression to be used
  - `index.js:7825`: Expected expression to be used
  - `index.js:7837`: Expected expression to be used
  - `index.js:7842`: Expected expression to be used
  - `index.js:7855`: Expected expression to be used
  - `index.js:7868`: Expected expression to be used
  - `index.js:7883`: Expected expression to be used
  - `index.js:7895`: Expected expression to be used
  - `index.js:7925`: Identifier '$4AOtR$useEffect' is imported but never used.
  - `index.js:7933`: Expected expression to be used
  - `index.js:7936`: Expected expression to be used
  - `index.js:8254`: Variable 'isFocusable' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:8254`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:8264`: Expected expression to be used
  - `index.js:8285`: Expected expression to be used
  - `index.js:8299`: Expected expression to be used
  - `index.js:8304`: Expected expression to be used
  - `index.js:8306`: Expected expression to be used
  - `index.js:8314`: Expected expression to be used
  - `index.js:8337`: Expected expression to be used
  - `index.js:8339`: Expected expression to be used
  - `index.js:8482`: Expected expression to be used
  - `index.js:8484`: Expected expression to be used
  - `index.js:8486`: Expected expression to be used
  - `index.js:8487`: Expected expression to be used
  - `index.js:8489`: Expected expression to be used
  - `index.js:8492`: Expected expression to be used
  - `index.js:8493`: Expected expression to be used
  - `index.js:8501`: Expected expression to be used
  - `index.js:8507`: Expected expression to be used
  - `index.js:8596`: Identifier 'useState' is imported but never used.
  - `index.js:8599`: Variable 'Container' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:8636`: Expected expression to be used
  - `index.js:8639`: Expected expression to be used
  - `index.js:8722`: Expected expression to be used
  - `index.js:8728`: Expected expression to be used
  - `index.js:8732`: Expected expression to be used
  - `index.js:8732`: React Hook useEffect has a missing dependency: 'setIsAnimating'
  - `index.js:8869`: Using a spread operator here creates a new object unnecessarily.
  - `index.js:9130`: Expected expression to be used
  - `index.js:9145`: Expected expression to be used
  - `index.js:9149`: Expected expression to be used
  - `index.js:9290`: Expected expression to be used
  - `index.js:9297`: Expected expression to be used
  - `index.js:9313`: Expected expression to be used
  - `index.js:9318`: Expected expression to be used
  - `index.js:9321`: Expected expression to be used
  - `index.js:9329`: Expected expression to be used
  - `index.js:9335`: Identifier 'useCallback5' is imported but never used.
  - `index.js:9335`: Identifier 'useRef2' is imported but never used.
  - `index.js:9335`: Identifier 'useState6' is imported but never used.
  - `index.js:9376`: Variable '$4e85f108e88277b8$export$265015d6dc85bf21' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:9376`: Variable '$4e85f108e88277b8$export$44644b8a16031b5b' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:9376`: Variable '$4e85f108e88277b8$export$717b2c0a523a0b53' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:9376`: Variable '$4e85f108e88277b8$export$b085522c77523c51' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:9376`: Variable '$4e85f108e88277b8$export$ebe63fadcdce34ed' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:9512`: Expected expression to be used
  - `index.js:9603`: Expected expression to be used
  - `index.js:9616`: Expected expression to be used
  - `index.js:9638`: Expected expression to be used
  - `index.js:9640`: Expected expression to be used
  - `index.js:9648`: Expected expression to be used
  - `index.js:9762`: Expected expression to be used
  - `index.js:9772`: Expected expression to be used
  - `index.js:9775`: Expected expression to be used
  - `index.js:9787`: Expected expression to be used
  - `index.js:9813`: Expected expression to be used
  - `index.js:9819`: Expected expression to be used
  - `index.js:9842`: Expected expression to be used
  - `index.js:9847`: Expected expression to be used
  - `index.js:9919`: Expected expression to be used
  - `index.js:10126`: Parameter 'align' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:10126`: Parameter 'size' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:10126`: Parameter 'valid' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:10327`: Expected expression to be used
  - `index.js:10352`: Expected expression to be used
  - `index.js:10354`: Expected expression to be used
  - `index.js:10359`: Expected expression to be used
  - `index.js:10361`: Expected expression to be used
  - `index.js:10403`: Expected expression to be used
  - `index.js:10425`: Expected expression to be used
  - `index.js:10437`: Expected expression to be used
  - `index.js:10442`: Expected expression to be used
  - `index.js:10449`: Expected expression to be used
  - `index.js:10462`: Parameter 'align' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:10462`: Parameter 'size' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:10462`: Parameter 'valid' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:10631`: Unexpected constant nullishness on the left-hand side of a "??" expression
  - `index.js:10656`: Expected expression to be used
  - `index.js:10711`: Expected expression to be used
  - `index.js:10714`: Expected expression to be used
  - `index.js:10720`: Expected expression to be used
  - `index.js:10741`: Expected expression to be used
  - `index.js:10747`: Expected expression to be used
  - `index.js:10759`: Expected expression to be used
  - `index.js:10771`: Expected expression to be used
  - `index.js:10777`: Expected expression to be used
  - `index.js:10781`: Expected expression to be used
  - `index.js:10788`: Expected expression to be used
  - `index.js:10795`: Expected expression to be used
  - `index.js:10796`: Expected expression to be used
  - `index.js:10815`: Expected expression to be used
  - `index.js:10863`: Expected expression to be used
  - `index.js:10868`: Expected expression to be used
  - `index.js:10898`: Expected expression to be used
  - `index.js:10942`: Expected expression to be used
  - `index.js:10950`: Expected expression to be used
  - `index.js:10997`: Expected expression to be used
  - `index.js:11008`: Expected expression to be used
  - `index.js:11012`: Expected expression to be used
  - `index.js:11019`: Expected expression to be used
  - `index.js:11030`: Expected expression to be used
  - `index.js:11034`: Expected expression to be used
  - `index.js:11048`: Expected expression to be used
  - `index.js:11054`: Expected expression to be used
  - `index.js:11060`: Expected expression to be used
  - `index.js:11066`: Expected expression to be used
  - `index.js:11072`: Expected expression to be used
  - `index.js:11078`: Expected expression to be used
  - `index.js:11085`: Expected expression to be used
  - `index.js:11090`: Expected expression to be used
  - `index.js:11094`: Expected expression to be used
  - `index.js:11098`: Expected expression to be used
  - `index.js:11101`: Expected expression to be used
  - `index.js:11128`: Expected expression to be used
  - `index.js:11135`: Expected expression to be used
  - `index.js:11152`: Expected expression to be used
  - `index.js:11158`: Expected expression to be used
  - `index.js:11175`: Expected expression to be used
  - `index.js:11187`: Expected expression to be used
  - `index.js:11189`: Expected expression to be used
  - `index.js:11202`: Expected to call `super()`.
  - `index.js:11203`: Expected expression to be used
  - `index.js:11234`: Expected expression to be used
  - `index.js:11235`: Expected expression to be used
  - `index.js:11238`: Expected expression to be used
  - `index.js:11243`: Expected expression to be used
  - `index.js:11252`: Expected expression to be used
  - `index.js:11254`: Expected to call `super()`.
  - `index.js:11255`: Expected expression to be used
  - `index.js:11273`: Expected expression to be used
  - `index.js:11381`: Expected expression to be used
  - `index.js:11467`: Variable '$01b77f81d0f07f68$export$b04be29aa201d4f5' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:11482`: Expected expression to be used
  - `index.js:11530`: Variable '$0393f8ab869a0f1a$export$c17561cb55d4db30' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:11564`: Expected expression to be used
  - `index.js:11595`: Expected expression to be used
  - `index.js:11613`: Identifier '$k3LOe$useRef' is imported but never used.
  - `index.js:11613`: Identifier '$k3LOe$useState' is imported but never used.
  - `index.js:11617`: Variable '$d2b4bc8c273e7be6$export$353f5b6fc5456de1' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:11618`: Expected expression to be used
  - `index.js:11634`: Expected expression to be used
  - `index.js:11640`: Expected expression to be used
  - `index.js:11720`: Expected expression to be used
  - `index.js:11721`: Expected expression to be used
  - `index.js:11726`: Expected expression to be used
  - `index.js:11804`: Variable '$7135fc7d473fd974$export$6e2c8f0811a474ce' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:11834`: Expected expression to be used
  - `index.js:11846`: Expected expression to be used
  - `index.js:11868`: Variable '$72a5793c14baf454$export$8b251419efc915eb' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:11878`: Variable '$63df2425e2108aa8$export$16e4d70cc375e707' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:11915`: Variable '$431f98aba6844401$export$1ff3c3f08ae963c0' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:11918`: Expected expression to be used
  - `index.js:12140`: Variable '$2cbb7ca666678a14$exports' is assigned a value but never used. Unused variables should start with a '\_'.
  - `index.js:12211`: Expected expression to be used
  - `index.js:12213`: Expected expression to be used
  - `index.js:12244`: Expected expression to be used
  - `index.js:12248`: Expected expression to be used
  - `index.js:12256`: Expected expression to be used
  - `index.js:12263`: Expected expression to be used
  - `index.js:12270`: Expected expression to be used
  - `index.js:12277`: Expected expression to be used
  - `index.js:12285`: Expected expression to be used
  - `index.js:12293`: Expected expression to be used
  - `index.js:12299`: Expected expression to be used
  - `index.js:12305`: Expected expression to be used
  - `index.js:12309`: Expected expression to be used
  - `index.js:12312`: Expected expression to be used
  - `index.js:12322`: Expected expression to be used
  - `index.js:12324`: Expected expression to be used
  - `index.js:12342`: Expected expression to be used
  - `index.js:12349`: Expected expression to be used
  - `index.js:12352`: Expected expression to be used
  - `index.js:12353`: Expected expression to be used
  - `index.js:12356`: Expected expression to be used
  - `index.js:12362`: Expected expression to be used
  - `index.js:12366`: Expected expression to be used
  - `index.js:12373`: Expected expression to be used
  - `index.js:12375`: Expected expression to be used
  - `index.js:12378`: Expected expression to be used
  - `index.js:12384`: Expected expression to be used
  - `index.js:12386`: Expected expression to be used
  - `index.js:12393`: Expected expression to be used
  - `index.js:12401`: Expected expression to be used
  - `index.js:12403`: Expected expression to be used
  - `index.js:12411`: Expected expression to be used
  - `index.js:12415`: Expected expression to be used
  - `index.js:12420`: Expected expression to be used
  - `index.js:12421`: Expected expression to be used
  - `index.js:12426`: Expected expression to be used
  - `index.js:12428`: Expected expression to be used
  - `index.js:12430`: Expected expression to be used
  - `index.js:12437`: Expected expression to be used
  - `index.js:12443`: Expected expression to be used
  - `index.js:12445`: Expected expression to be used
  - `index.js:12467`: Expected expression to be used
  - `index.js:12471`: Expected expression to be used
  - `index.js:12474`: Expected expression to be used
  - `index.js:12475`: Expected expression to be used
  - `index.js:12485`: Expected expression to be used
  - `index.js:12488`: Expected expression to be used
  - `index.js:12496`: Expected expression to be used
  - `index.js:12500`: Expected expression to be used
  - `index.js:12505`: Expected expression to be used
  - `index.js:12507`: Expected expression to be used
  - `index.js:12509`: Expected expression to be used
  - `index.js:12514`: Expected expression to be used
  - `index.js:12516`: Expected expression to be used
  - `index.js:12518`: Expected expression to be used
  - `index.js:12521`: Expected expression to be used
  - `index.js:12524`: Expected expression to be used
  - `index.js:12534`: Expected expression to be used
  - `index.js:12536`: Expected expression to be used
  - `index.js:12540`: Expected expression to be used
  - `index.js:12543`: Expected expression to be used
  - `index.js:12545`: Expected expression to be used
  - `index.js:12690`: Expected expression to be used
  - `index.js:12694`: Expected expression to be used
  - `index.js:12706`: Expected expression to be used
  - `index.js:12710`: Expected expression to be used
  - `index.js:12729`: Expected expression to be used
  - `index.js:12731`: Expected expression to be used
  - `index.js:12732`: Expected expression to be used
  - `index.js:12771`: Expected expression to be used
  - `index.js:12796`: Expected expression to be used
  - `index.js:12804`: Parameter 'props' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:12809`: Expected expression to be used
  - `index.js:12823`: Expected expression to be used
  - `index.js:12840`: Parameter 'props' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:12861`: Expected expression to be used
  - `index.js:12888`: Expected expression to be used
  - `index.js:12897`: Expected expression to be used
  - `index.js:12906`: Expected expression to be used
  - `index.js:12945`: Expected expression to be used
  - `index.js:12964`: Expected expression to be used
  - `index.js:12975`: Expected expression to be used
  - `index.js:12978`: Expected expression to be used
  - `index.js:13005`: Expected expression to be used
  - `index.js:13011`: Expected expression to be used
  - `index.js:13026`: Expected expression to be used
  - `index.js:13028`: Expected expression to be used
  - `index.js:13091`: Expected expression to be used
  - `index.js:13102`: Expected expression to be used
  - `index.js:13121`: Expected expression to be used
  - `index.js:13136`: Expected expression to be used
  - `index.js:13138`: Expected expression to be used
  - `index.js:13140`: Expected expression to be used
  - `index.js:13145`: Expected expression to be used
  - `index.js:13147`: Expected expression to be used
  - `index.js:13171`: Expected expression to be used
  - `index.js:13183`: Expected expression to be used
  - `index.js:13189`: Expected expression to be used
  - `index.js:13195`: Expected expression to be used
  - `index.js:13280`: Expected expression to be used
  - `index.js:13284`: Expected expression to be used
  - `index.js:13286`: Expected expression to be used
  - `index.js:13288`: Expected expression to be used
  - `index.js:13289`: Expected expression to be used
  - `index.js:13304`: Expected expression to be used
  - `index.js:13319`: Expected expression to be used
  - `index.js:13323`: Expected expression to be used
  - `index.js:13325`: Expected expression to be used
  - `index.js:13333`: Expected expression to be used
  - `index.js:13350`: Expected expression to be used
  - `index.js:13354`: Expected expression to be used
  - `index.js:13356`: Expected expression to be used
  - `index.js:13367`: Expected expression to be used
  - `index.js:13370`: Expected expression to be used
  - `index.js:13374`: Expected expression to be used
  - `index.js:13391`: Expected expression to be used
  - `index.js:13394`: Expected expression to be used
  - `index.js:13401`: Expected expression to be used
  - `index.js:13403`: Expected expression to be used
  - `index.js:13405`: Expected expression to be used
  - `index.js:13411`: Expected expression to be used
  - `index.js:13443`: Expected expression to be used
  - `index.js:13449`: Expected expression to be used
  - `index.js:13452`: Expected expression to be used
  - `index.js:13478`: Expected expression to be used
  - `index.js:13484`: Expected expression to be used
  - `index.js:13490`: Expected expression to be used
  - `index.js:13557`: Expected expression to be used
  - `index.js:13564`: Expected expression to be used
  - `index.js:13572`: Expected to call `super()`.
  - `index.js:13573`: Expected expression to be used
  - `index.js:13593`: Expected expression to be used
  - `index.js:13596`: Expected expression to be used
  - `index.js:13608`: Expected expression to be used
  - `index.js:13617`: Expected expression to be used
  - `index.js:13621`: Expected expression to be used
  - `index.js:13683`: Expected expression to be used
  - `index.js:13726`: Expected expression to be used
  - `index.js:13735`: Expected expression to be used
  - `index.js:13768`: Expected expression to be used
  - `index.js:13805`: Expected expression to be used
  - `index.js:13838`: Expected expression to be used
  - `index.js:13840`: Expected expression to be used
  - `index.js:13851`: Expected expression to be used
  - `index.js:13857`: Expected expression to be used
  - `index.js:13863`: Expected expression to be used
  - `index.js:13866`: Expected expression to be used
  - `index.js:13906`: Expected expression to be used
  - `index.js:13908`: Expected expression to be used
  - `index.js:13923`: Expected expression to be used
  - `index.js:13944`: Identifier '$kM2ZM$useCallback' is imported but never used.
  - `index.js:13944`: Identifier '$kM2ZM$useState' is imported but never used.
  - `index.js:13957`: Variable '$3674c52c6b3c5bce$export$ecabc99eeffab7ca' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:14002`: Variable '$3674c52c6b3c5bce$export$d9b273488cd8ce6f' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:14032`: Expected expression to be used
  - `index.js:14119`: Expected to call `super()`.
  - `index.js:14120`: Expected expression to be used
  - `index.js:14160`: Variable '$3674c52c6b3c5bce$export$2ce376c2cc3355c8' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:14160`: Variable '$3674c52c6b3c5bce$export$4b1545b4f2016d26' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:14229`: Expected expression to be used
  - `index.js:14249`: Expected expression to be used
  - `index.js:14265`: Expected expression to be used
  - `index.js:14304`: Variable '$de32f1b87079253c$export$3ddf2d174ce01153' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:14313`: Expected expression to be used
  - `index.js:14375`: Expected expression to be used
  - `index.js:14380`: Expected expression to be used
  - `index.js:14471`: Parameter 'active' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:14471`: Parameter 'disabled' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:14471`: Parameter 'loading' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:14508`: Parameter 'theme' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:14596`: Variable 'href' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:14597`: Variable 'onClick' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:14600`: Variable 'LinkWrapper' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:14913`: Expected expression to be used
  - `index.js:14971`: Expected expression to be used
  - `index.js:15048`: Expected to call `super()`.
  - `index.js:15049`: Expected expression to be used
  - `index.js:15055`: Expected expression to be used
  - `index.js:15105`: Expected expression to be used
  - `index.js:15123`: Expected expression to be used
  - `index.js:15216`: Expected expression to be used
  - `index.js:15218`: Expected expression to be used
  - `index.js:15220`: Expected expression to be used
  - `index.js:15224`: Expected expression to be used
  - `index.js:15227`: Expected expression to be used
  - `index.js:15232`: Expected expression to be used
  - `index.js:15291`: Expected expression to be used
  - `index.js:15375`: Expected expression to be used
  - `index.js:15382`: Expected expression to be used
  - `index.js:15387`: Expected expression to be used
  - `index.js:15525`: Expected expression to be used
  - `index.js:15535`: Expected expression to be used
  - `index.js:15538`: Expected expression to be used
  - `index.js:15546`: Expected expression to be used
  - `index.js:15648`: Expected expression to be used
  - `index.js:15655`: Expected expression to be used
  - `index.js:15714`: Expected expression to be used
  - `index.js:15744`: Expected expression to be used
  - `index.js:15765`: Expected expression to be used
  - `index.js:15772`: Expected expression to be used
  - `index.js:15785`: Expected expression to be used
  - `index.js:15996`: Variable 'id' is declared but never used. Unused variables should start with a '\_'.
  - `index.js:16076`: Expected expression to be used
  - `index.js:16086`: Expected expression to be used
  - `index.js:16089`: Expected expression to be used
  - `index.js:16097`: Expected expression to be used

  </details>
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 17 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 2.4 MB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 350.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 253.4 KB of code from outside its repository, mostly from @storybook/icons, use-sync-external-store, @storybook/global. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: tools (slot), emptyState (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: semver 7.8.0 (moderate, GHSA-rfgr-cjwv-66j6, fixed in 7.8.6). Update or replace them, critical ones first. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Content3"] --> c["Tabs"]
  p1["EmptyTabContent"] --> c
  p2["FlexBar"] --> c
  p3["TabBar"] --> c
  p4["TabButton"] --> c
  p5["TabErrorBoundary"] --> c
  p6["Wrapper5"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Tabs
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tabs: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogPortal: [0.28, 0.58]
    CursorHandle: [0.28, 0.64]
    DialogPortal: [0.28, 0.58]
    Follower: [0.28, 0.53]
    ListboxOptions: [0.28, 0.69]
    MenuItems: [0.28, 0.68]
    NavigationMenuContent: [0.28, 0.63]
    NumberFieldScrubAreaCursor: [0.28, 0.89]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogPortal](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogportal.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has a tab that can show content. Not found in this one: what it is for. Not found in AlertDialogPortal: what it is for and what it is made of. |
| [CursorHandle](../compose-foundation/foundation-cursorhandle.md) | foundation | Jetpack Compose | 74.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has a tab that can show content. Not found in this one: what it is for. Not found in CursorHandle: what it is for and what it is made of. |
| [DialogPortal](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogportal.md) | @radix-ui/react-dialog | React | 71.0 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has a tab that can show content. Not found in this one: what it is for. Not found in DialogPortal: what it is for and what it is made of. |
| [Follower](../vueuc/vueuc-follower.md) | vueuc | Vue | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has a tab that can show content. Not found in this one: what it is for. Not found in Follower: what it is for and what it is made of. |
| [ListboxOptions](../rhodist-pilot-headlessui/headlessui-react-listboxoptions.md) | @headlessui/react | React | 77.7 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has a tab that can show content. Not found in this one: what it is for. Not found in ListboxOptions: what it is for and what it is made of. |
| [MenuItems](../rhodist-pilot-headlessui/headlessui-react-menuitems.md) | @headlessui/react | React | 76.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has a tab that can show content. Not found in this one: what it is for. Not found in MenuItems: what it is for and what it is made of. |
| [NavigationMenuContent](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenucontent.md) | @radix-ui/react-navigation-menu | React | 74.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has a tab that can show content. Not found in this one: what it is for. Not found in NavigationMenuContent: what it is for and what it is made of. |
| [NumberFieldScrubAreaCursor](../mui-base-ui/base-ui-react-numberfieldscrubareacursor.md) | @base-ui/react | React | 89.3 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has a tab that can show content. Not found in this one: what it is for. Not found in NumberFieldScrubAreaCursor: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
