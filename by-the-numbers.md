# By the numbers

Data collected on 2026-08-24 from the repository snapshot at version 0.4.0.

HybridRAG is a Python-only project with a substantial implementation and a comparatively compact test tree. The figures below are a snapshot, not a quality score.

## Snapshot

| Measure | Value |
| --- | ---: |
| Python code | 61,309 lines |
| Source files | 110 |
| Test files | 32 |
| Language | 100% Python |
| Supported Python | 3.11+ |
| Commits | 101 |
| History covered | 2025-12-15 to 2026-08-24 |
| Contributors | 1 |
| Current version | 0.4.0 |
| Tags | 1 |
| Direct dependencies | 17 |
| Optional-dependency groups | 9 |
| Examples | 9 |
| Notebooks | 5 |
| CI workflows | 4 |
| Source TODO/FIXME/HACK comments | 0 |

The project metadata and dependency groups are described in [Dependencies](reference--dependencies). The complete runtime settings are in [Configuration](reference--configuration).

## Size

```mermaid
xychart-beta
    title "Python lines of code"
    x-axis ["Python"]
    y-axis "Lines" 0 --> 65000
    bar [61309]
```

The six largest Python files are concentrated in the engine and API implementation:

| File | Lines |
| --- | ---: |
| `src/hybridrag/engine/operate.py` | 5,246 |
| `src/hybridrag/engine/base_engine.py` | 4,118 |
| `src/hybridrag/engine/kg/mongo_impl.py` | 4,106 |
| `src/hybridrag/engine/utils.py` | 3,434 |
| `src/hybridrag/engine/api/routers/document_routes.py` | 3,255 |
| `src/hybridrag/core/rag.py` | 2,851 |

These hotspots show where most behavior is concentrated: query orchestration, storage, shared engine utilities, document APIs, and the public `HybridRAG` facade. Changes in these files deserve focused regression tests.

## Activity

| Month | Commits |
| --- | ---: |
| Dec 2025 | 14 |
| Jan 2026 | 54 |
| Feb 2026 | 1 |
| Apr 2026 | 7 |
| Jul 2026 | 10 |
| Aug 2026 | 15 |

```mermaid
xychart-beta
    title "Commits by month"
    x-axis ["Dec 2025", "Jan 2026", "Feb 2026", "Apr 2026", "Jul 2026", "Aug 2026"]
    y-axis "Commits" 0 --> 60
    bar [14, 54, 1, 7, 10, 15]
```

January accounts for 53% of the recorded commits and marks the main construction sprint. August 2026 saw a second burst of 15 commits, split between the v0.4.0 release hardening and the addition of automated wiki refresh CI. See [Project lore](lore) for the narrative.

## Bot-attributed commits

Of the 101 commits, 57 (56%) carry a `Co-Authored-By: Claude` trailer, indicating AI-assisted development. No commits are attributed to automation bots (`factory-droid[bot]`, `dependabot[bot]`, `github-actions[bot]`). This count is a lower bound on AI-assisted work since inline tools like Copilot leave no trace in git history.

## Delivery signals

The repository has four GitHub Actions workflows: `.github/workflows/ci.yml`, `.github/workflows/publish.yml`, `.github/workflows/test.yml`, and `.github/workflows/droid-wiki-refresh.yml`. The first three cover pull-request checks, scheduled and live tests, package validation, and PyPI publication. The fourth automatically regenerates and publishes this wiki when source files change on `main`.

The nine examples and five notebooks provide a sizeable learning surface relative to the 110 source files. The absence of TODO, FIXME, and HACK markers in source means known work is not tracked inline; contributors should use issues and ADRs rather than assuming the source contains a maintenance backlog.

## What the numbers reveal

- The engine is mature enough to have separate public API, engine API, storage, graph, and retrieval layers, but several large files remain high-risk change areas.
- The project is maintained by one contributor, so explicit tests, ADRs, and release gates carry more continuity than informal team knowledge.
- Most activity happened in short, intensive periods. August 2026 split between retrieval correctness work and CI automation for documentation.
- The test-file count is about 29% of the source-file count. File counts do not measure coverage, so use the commands in [Testing](how-to-contribute--testing) for change-specific validation.
