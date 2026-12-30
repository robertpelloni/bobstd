# bobstd

**The BDK standard library** — the shared library surface the BDK layers and the boblibs family build against. A member of the BDK family (United Beats Technology Company / United Beats LLC), inside BDK alongside bobtk, blang, bobwm, and bobos.

## Status — Dec 30, 2026

**Repo created Dec 30, 2026 on Robert's ruling** ("bobstd repo" — board item 31). bobstd was named in the BDK scheme on Dec 18, 2026 but never staged; whether it should be a repository of its own or only a layer inside blang was an open question until this ruling settled it: **repo**.

**Contents: none yet.** This filing is the repo + scope + builder prompt, per the family's staging discipline (no build cycles for new projects). No code, no pins, nothing combined.

## Scope

The standard library for the BDK stack:

- The common types, containers, strings, memory, and platform surface that bobtk / bobwm / bobos programs share, so each layer stops re-deriving them.
- In the blang seed design (Dec 18, 2026), the merged commons of the C++/Java union — one memory model, per-language front ends — were named as the standard library's substance: "merged commons as stdlib." bobstd is where that stdlib lives as it takes shape.
- In boblibs terms, bobstd is the in-house provider behind the most fundamental contract slots; S2 contracts that bottom out (math is the first, Dec 30, 2026) bottom out here.

What bobstd is NOT: not a category collection (those are the S1 shelves), not the contract layer (that is `boblibs/contracts/`), and not a dump of upstream code — providers stay in their own trees behind contracts.

## License

No LICENSE file in this repository as of Dec 30, 2026 (the BDK family license is a separate open ruling).

Program record: the BDK split registry, held by the BDK hub lane.
