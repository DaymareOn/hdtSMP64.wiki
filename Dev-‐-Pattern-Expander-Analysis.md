# XML Pattern Expander — Analysis

A developer's guide to the SMP XML **pattern** system: what it is, how it is built, where it plugs
into the rest of FSMP, and how to extend it.

> **One line.** A *pattern* is a parameterized macro for physics XML. `expandPatterns` rewrites a
> document — substituting `${...}`, unrolling `<repeat>`, replacing each `<pattern>` use with its
> definition's body, dropping `<pattern-default>` — into **ordinary** `bone`/`generic-constraint`/etc.
> elements **before any parser sees it**. Everything downstream (the runtime loader, XSD, Schematron,
> redundancy, NIF bone-ref) then works unchanged.

> Mod authors: the [Patterns: reusable macros](https://github.com/DaymareOn/FSMP-Validator/wiki/40-%E2%80%90-Patterns-reusable-constraint-macros)
> page on the validator wiki is the user-facing guide.

---

## The core idea: a front-end macro layer

Patterns add **no** new concept to the physics engine. The expander is a pure text→text pass that runs
*in front of* every consumer of physics XML, so a pattern can do nothing a hand-written file could not —
it only saves the typing, and nothing downstream needs to know patterns exist.

The catch is that there isn't one parser downstream of another: the runtime and the validators each read
and parse the file **independently**. So "downstream invariance" is not free — the expander has to run at
the head of **every** parse site, or a validator would check raw `<pattern>` elements the runtime never sees.

```
  physics XML on disk
        │
        ▼
  expandPatterns(raw, options)        ← src/Patterns/hdtXmlPatternExpander.cpp  (pure pugixml + STL)
        │   ${...} substitution, <repeat> unroll, <pattern> → body, <pattern-default> removed
        ▼
  expanded XML (ordinary elements)  ──►  runtime loader / XSD / Schematron / redundancy / bone-ref
```

---

## The five parse sites

Every independent reader of a physics XML runs the expander first. The four validator sites share one
seam, [`readAndExpandPhysicsXml`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/Validator/Utils/hdtPhysicsXmlSource.h);
the runtime reads through the BSA VFS and calls `expandPatterns` directly.

| Consumer | File | On a malformed pattern |
| --- | --- | --- |
| Runtime loader | [hdtSkyrimSystem.cpp](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/hdtSkyrimSystem.cpp) | fail closed — no physics for the item, logged |
| XSD validator | [hdtXSDValidator.cpp](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/Validator/Validators/hdtXSDValidator.cpp) | **reports** each expansion diagnostic (the canonical reporter of broken physics XML) |
| Schematron validator | [hdtSCHValidator.cpp](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/Validator/Validators/hdtSCHValidator.cpp) | bails quietly (XSD owns the report); also re-attributes generated-content lines via the source map |
| Redundancy analyzer | [hdtAssetValidator.cpp](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/Validator/hdtAssetValidator.cpp) | bails quietly |
| NIF bone-ref validator | [hdtNIFBoneRefValidator.cpp](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/Validator/Validators/hdtNIFBoneRefValidator.cpp) | bails quietly |

That XSD-owns-the-report / others-bail split is the codebase's existing convention for malformed XML; the
expander follows it rather than reporting the same error five times.

---

## The expander pipeline

[`expandPatterns(const std::string& raw, const PatternOptions&)`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/Patterns/hdtXmlPatternExpander.cpp)
returns a `PatternExpansion { xml, ok, changed, diags, sourceMap }`:

1. **Short-circuit.** If `raw` doesn't even contain the substring `"<pattern"`, return it **untouched**
   (no parse, no serialize). The overwhelming majority of existing files hit this and stay byte-identical
   at zero cost. A coincidental substring (e.g. inside a comment) is caught later by a `sawAny` guard that
   still returns the original bytes.
2. **Parse** with pugixml at full fidelity (`parse_full`: comments, PIs, declaration preserved).
3. **Collect definitions** into a registry keyed by `fullName` (namespaced) → `version` → `PatternDef`,
   first from `options.libraries` in load order, then from the file (so the file, and later libraries,
   override earlier ones).
4. **Rebuild** the tree into a fresh document: copy ordinary nodes, drop `<pattern-default>`, unroll
   `<repeat>`, and replace each `<pattern>` use with its definition's body — substituting `${...}`.
5. **Serialize** back to text, then derive the source map and strip the transient markers (below).

**Fail closed.** An undefined pattern, a missing required parameter, an unknown `${x}`, a bad/over-cap
`<repeat count>`, a recursion/element-cap breach, or a parse failure all yield `ok == false` with
`xml == raw`. Callers must never feed a half-expanded document to a parser.

### Grammar

- `${name}` resolves a parameter or a `<repeat>` loop variable. `${name±N}` does bounded integer
  arithmetic, where the base is a loop variable or a parameter whose value parses as an integer (so
  `count="${rows-1}"` works). No general expressions by design.
- `<repeat var count [from]>` binds `var` to `from … from+count-1` (default `from=0`); nest two for a 2-D
  grid. Parameter values at a use site are substituted in the **outer** scope; a pattern body sees only
  its own parameters (hygienic).

### Shared libraries, namespacing, versioning

`PatternOptions::libraries` is a load-ordered list of `PatternLibrary { xml, origin }`.
[`getGlobalPatternLibraries()`](https://github.com/DaymareOn/hdtSMP64/blob/dev/src/Patterns/hdtPatternLibrary.h)
scans `Data/SKSE/Plugins/hdtSkinnedMeshConfigs/patterns/*.xml` once (filename order, cached) and both the
runtime and the validator seam pass it in. `author=` makes the registry key `author.name`; `version=` +
`<pattern version="…">` pin a version; a clash within one source is an error, a clash across sources is a
last-wins override with a warning.

### Source map (diagnostics)

Schematron reports by byte offset, and expansion shifts line numbers. To keep diagnostics
author-meaningful, expansion plants two transient marker attributes during the rebuild —`_fsmp_pat` on a
pattern-generated element (→ pattern name + use line) and `_fsmp_ln` on a hand-written element (→ its
original line) — serializes, then a single pass slices each marker's subtree span (`subtreeEnd`, a
name-agnostic tag-depth scan) into a `PatternSourceMap` range and **strips the markers**, remapping
offsets with a prefix-sum table (O(n log n)). The clean output therefore carries no markers, and
`PatternSourceMap::find(offset)` returns the innermost range so Schematron can report the original line
(hand-written) or the pattern use line (generated).

---

## Trust boundary

XML is external input, so expansion is bounded: recursion depth (default 8), per-`<repeat>` count
(10 000), and total emitted elements (50 000). Each converts a blow-up into a clean `Error` diagnostic
rather than a hang or OOM. See `PatternLimits`.

---

## Testing

The engine is pure pugixml + STL, so it has its own standalone doctest suite,
[`tests/patterns`](https://github.com/DaymareOn/hdtSMP64/tree/dev/tests/patterns), built only when
`-DBUILD_PATTERN_TESTS=ON` (linking just pugixml + doctest — no CommonLibSSE/Bullet/TBB). It covers
substitution, defaults, repeat/arithmetic/nesting, every error path, the caps, the source map, and the
library/namespacing/versioning rules, plus a golden over the shipped `docs/examples/patterns_cape_tissue.xml`.

```
cmake --preset user-vs2022-windows-avx2 -DBUILD_PATTERN_TESTS=ON
cmake --build out/build/user-vs2022-windows-avx2 --config Release --target xml_pattern_tests
./out/build/user-vs2022-windows-avx2/tests/patterns/Release/xml_pattern_tests.exe
```

---

## Extending it

- **A new grammar construct** lives entirely in the engine. Add a branch in `expandChildren` (or a
  `handleX` helper alongside `handleRepeat`/`handlePatternUse`), keep it pure, and add doctest cases —
  no game build needed to iterate.
- **A new physics-XML consumer** must call the expander too, or it will diverge from the others: read via
  `readAndExpandPhysicsXml` (loose files) or `expandPatterns` directly (BSA), feed the expanded `xml`
  to your parser, and decide whether to report expansion errors or bail (the XSD validator is the
  canonical reporter; everything else bails).
- **Editor support** for any new element lives in the schema, in the FSMP-Validator repo
  (`skse/plugins/hdtSkinnedMeshConfigs/hdtSMP64.xsd`); pattern bodies are intentionally lax (`xsd:any`)
  because they carry `${placeholders}` the strict types would reject — the expanded output is validated
  strictly instead.
