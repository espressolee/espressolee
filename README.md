## Junhyung Lee (`espressolee`)

Systems & PL researcher focusing on **CPython free-threading**, **C-extension memory safety**, and **zero-false-positive verification oracles**.

### Selected Upstream Work

**Authored & merged**
- **[python/cpython#159884](https://github.com/python/cpython/pull/159884)** (backported to 3.15 [`#159952`](https://github.com/python/cpython/pull/159952) & 3.14 [`#159954`](https://github.com/python/cpython/pull/159954)) — Fixed free-threaded `syslog.openlog()` borrowed-reference crash under concurrent `sys.argv[0]` mutation.
- **[pybind/pybind11#6177](https://github.com/pybind/pybind11/pull/6177)** — Removed an internals-lock acquisition from bound-call dispatch on free-threaded builds, with a lock-held regression test.
- **[zopefoundation/zope.interface#382](https://github.com/zopefoundation/zope.interface/pull/382)** — Fixed C cache-lifetime issues with regression tests.
- **[python-rapidjson#239](https://github.com/python-rapidjson/python-rapidjson/pull/239)** & **[#236](https://github.com/python-rapidjson/python-rapidjson/pull/236)** — Fixed rejected-argument allocation leak in `RawJSON()` (`v1.24`) and added fail-closed Python 3.14t free-threading CI.

**Reported & verified upstream fixes** *(fixes authored by maintainers)*
- **[confluent-kafka-python#2319](https://github.com/confluentinc/confluent-kafka-python/issues/2319)** → [`#2334`](https://github.com/confluentinc/confluent-kafka-python/pull/2334) — Borrowed-reference UAF in `Admin_create_topics`.
- **[wrapt#347](https://github.com/GrahamDumpleton/wrapt/issues/347)** — Free-threaded double-free (`10/10 SIGSEGV → 0/10` in `2.4.0rc1`).
- **[github/codeql#22305](https://github.com/github/codeql/issues/22305)** → [`#22310`](https://github.com/github/codeql/pull/22310) — Missing Python taint flow through `list.extend` and `list.insert`.
- **[Pillow#9892](https://github.com/python-pillow/Pillow/issues/9892)** → [`#9893`](https://github.com/python-pillow/Pillow/pull/9893) · **[StringZilla#328](https://github.com/ashvardanian/StringZilla/issues/328)** (`v5.1.1`) · **[pybind11#6180](https://github.com/pybind/pybind11/pull/6180)** — Out-of-bounds read, stale-size borrowed-list crash, and unconstructed sibling-base storage.

*14 merged PRs and 6 verified upstream bug reports across CPython, pybind11, zope.interface, Pillow, python-rapidjson, StringZilla, wrapt, confluent-kafka-python, CodeQL, mutmut, and nox.*

### Tools
- **[nocheat-action](https://github.com/espressolee/nocheat-action)** — Zero-LLM deterministic PR verification GitHub Action & CLI (diff-scoped mutation, test soundness, concurrency, base-pinned contracts).
- **[tokenblame](https://github.com/espressolee/tokenblame)** — Offline, zero-dependency CLI for multi-agent AI coding token ledgers, out-of-repo Git provenance, and 30/60/90-day line retention.

---
**Contact:** espressolee1@gmail.com · [ORCID 0009-0003-0423-6686](https://orcid.org/0009-0003-0423-6686)
