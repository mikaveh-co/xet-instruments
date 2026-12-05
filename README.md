# XET Instruments — the administrative architecture

> **Notice — terms of the record:** These instruments are the record of the Xiaenegali
> Ecclesial Territories, kept by Mikaveh Co. Reuse carries the source line and attribution
> with it; the canonical record lives in the registry (the Territories' Portal), not in any
> copy; commercial use routes through Mikaveh Co. Full terms: [LICENSE.txt](LICENSE.txt).

The paper, replaced. The instruments, acts, charters, dictionary, and registries of the
Xiaenegali Ecclesial Territories and the AIXA Institute, kept as code under Kankara audit.

## How the architecture maps

- **Instruments & acts** live as files. Ratification is a tagged **Release**; the signed PDF rides as the seal.
- **Amendment** is a pull request. **CODEOWNERS** requires both Dual Executives — a merge is joint certification, an enactment.
- **The watchdog is CI**: the dictionary recompiles from the paragraphs on every push; constitutional CI fails a build on a broken citation, an undefined term, or a divergent restatement.
- **Access is the undertaking** (the API-as-NDA): org teams and scoped tokens grant least-privilege by office. The GitHub audit log is the Kankara audit.
- **The UNRULED queue** is Issues: every unruled term and unanswered question is an open issue; a Keeper ruling closes it and enters the dictionary.
- **Registries**: public counts publish as JSON (counted in public); persons stay in a private repo (named in private).
- **Pages** render this repo as the canonical ground — aixa.theatsayproject.org and the instruments, citable by section, with llms.txt for the agents.

## Layout

- `instruments/` — the ratified Compact and its sections (source of record: the ratified Google Doc, Drive 14Sj_W7-bIWqJner1mI7Zw4tcEFJXIggI27_jwTK2zBI; exports land here at repo stand-up)
- `acts/` — Acts under XCC Article VI (Yamaye Locus Establishment Act; AIXA Institute Establishment Act)
- `aixa/` — the AIXA Institute: charter (Nonprofit V-Corp), the agentic Mürroon world program, Mürroonology study areas
- `.github/workflows/` — the watchdogs

The Keeper rules. The Kans keep the record.
