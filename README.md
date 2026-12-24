## Junhyung Lee (`espressolee`)

Working on **CPython free-threading**, **C-extension memory safety**, and **reproducible checks for concurrency bugs**.

### Selected Upstream Work

**Authored & merged**
- **[python/cpython#159884](https://github.com/python/cpython/pull/159884)** (backported to 3.15 [`#159952`](https://github.com/python/cpython/pull/159952) & 3.14 [`#159954`](https://github.com/python/cpython/pull/159954)) — Fixed free-threaded `syslog.openlog()` borrowed-reference crash under concurrent `sys.argv[0]` mutation.
- **[pybind/pybind11#6177](https://github.com/pybind/pybind11/pull/6177)** — Removed an internals-lock acquisition from bound-call dispatch on free-threaded builds, with a lock-held regression test.
- **[zopefoundation/zope.interface#382](https://github.com/zopefoundation/zope.interface/pull/382)** — Fixed C cache-lifetime issues with regression tests.
- **[python-rapidjson#239](https://github.com/python-rapidjson/python-rapidjson/pull/239)** & **[#236](https://github.com/python-rapidjson/python-rapidjson/pull/236)** — Fixed an allocation leak in `RawJSON()` when its argument is rejected (`v1.24`), and added a Python 3.14t CI job on the `free-threaded` branch.

**Reported or caught in review, fixed upstream by others**
- **[confluent-kafka-python#2319](https://github.com/confluentinc/confluent-kafka-python/issues/2319)** → [`#2334`](https://github.com/confluentinc/confluent-kafka-python/pull/2334) — Borrowed-reference use-after-free in `Admin_create_topics`.
- **[wrapt#347](https://github.com/GrahamDumpleton/wrapt/issues/347)** — Free-threaded double-free (10/10 runs crashed on `2.3.0`, 0/10 on `2.4.0.dev3`; fixed in `2.4.0`).
- **[github/codeql#22305](https://github.com/github/codeql/issues/22305)** → [`#22310`](https://github.com/github/codeql/pull/22310) — Missing Python taint flow through `list.extend` and `list.insert`.
- **[Pillow#9852](https://github.com/python-pillow/Pillow/issues/9852)** → [`#9853`](https://github.com/python-pillow/Pillow/pull/9853), **[#9892](https://github.com/python-pillow/Pillow/issues/9892)** → [`#9893`](https://github.com/python-pillow/Pillow/pull/9893) & **[#9919](https://github.com/python-pillow/Pillow/pull/9919)** (review) — Free-threaded crash in `Image.point()`, an out-of-bounds read when `__len__` overstates the length, and a JPEG `qtables` crash caught before merge.
- **[StringZilla#328](https://github.com/ashvardanian/StringZilla/issues/328)** (`v5.1.1`) & **[pybind11#6180](https://github.com/pybind/pybind11/pull/6180)** (review) — Free-threaded crash in `Strs(list)` when the list shrinks, and leftover storage for a sibling base that was never constructed.

### Tools
- **[ft-safety-harness](https://github.com/espressolee/ft-safety-harness)** — Runs base, candidate, and control commands repeatedly in subprocesses and records crashes and timeouts, for testing free-threaded fixes.
- **[nocheat-action](https://github.com/espressolee/nocheat-action)** — Deterministic PR checks for GitHub Actions and the command line, with no LLM calls: mutation testing on the diff, test soundness, and contracts read from the base branch.
- **[tokenblame](https://github.com/espressolee/tokenblame)** — Offline CLI that estimates AI coding cost from local logs and samples how many of the added lines remain after 30, 60, and 90 days.

---
**Contact:** espressolee1@gmail.com · [ORCID 0009-0003-0423-6686](https://orcid.org/0009-0003-0423-6686)
