# Band factory

One human dispatch started the Dossier build. Three Codex seats shared a result checkout and advanced each stage only after the Reviewer accepted the exact candidate commit. The run reached Stage 4 in **1h 56m 44s** from the first to the last seat text message. The Reviewer rejected two candidates after their shipped checks passed. [Band room export](room.json) · [Run closeout](room.json#L18136)

## Seats and handoffs

| Seat | Band identity | Model and effort | Responsibility |
| --- | --- | --- | --- |
| [Coordinator](mandates/coordinator.md) | `@frankzhu94/coordinator` | `gpt-6.2-sol`, medium | Read the current spec, send complete handoffs, and advance on acceptance |
| [Implementer](mandates/implementer.md) | `@frankzhu94/implementer` | `gpt-6.2-sol`, medium | Own the current stage’s code and send the candidate commit for review |
| [Reviewer](mandates/reviewer.md) | `@frankzhu94/reviewer` | `gpt-6-astra`, high | Check the named commit in isolation, probe gaps in the shipped suite, and decide whether it can advance |

The Coordinator sent the full current spec and assignment in numbered direct mentions. The Implementer paused edits after posting its commit. If review found a defect, the Implementer returned a new commit for review. On acceptance, the Coordinator preserved the stage folder and copied it forward before opening the next spec. The published mandates are the ones used in the room. [Mandate revision](https://github.com/Xuefeng-Zhu/band-dossier/commit/81252e38b94285dbd73d08a7dfb833174a18324a) · [Dispatch](factory-tools/DISPATCH.md)

The shared checkout gave every seat access to the same candidate and its Git history. A scoped host runner kept Git writes and isolated Docker checks behind a local queue, so seats could finish without interactive approvals. The runner confined commits to the active stage and checked a clean checkout of the supplied revision. The seat mandates define the reusable workflow. The dispatch and supplemental probes carry the Dossier requirements. [Runner](factory-tools/continuation_operations.py) · [Review runner](factory-tools/review_check.py)

## What review changed

| Stage | Rejected candidate and finding | Fix and acceptance |
| --- | --- | --- |
| 1 | `8a4c36b` could give up on the required exact-domain search after free provider refusals. It also missed short synthetic credential values during audit scrubbing. [Rejection](room.json#L5809) | `7d0a278` recovered when the sixth exact-domain attempt succeeded after five free refusals. The Reviewer also checked persistent refusal and credential redaction. [Acceptance](room.json#L6806) |
| 4 | `0f1ed81` returned HTTP 422 for non-string domains in a batch request. The spec required HTTP 400 for the wrong JSON type. [Rejection](room.json#L16850) | `ce35abb` validates member types before enqueueing work. The Reviewer checked error precedence, unchanged state, and zero provider traffic for rejected requests. [Acceptance](room.json#L18028) |

Stages 2 and 3 passed on their first candidates. Independent review also exercised private evidence round trips, contextual USD parsing, predecessor imports, and provider failures. The evidence probe compared two builds with identical public results and different underlying evidence. Import preserved each build’s records without provider calls. [Evidence review plan](room.json#L2640) · [Run closeout](room.json#L18136)

## Accepted stages

| Stage | Accepted commit | Shipped checks, cumulative | USD currency cases | Chromium captures | Independent checks |
| --- | --- | ---: | ---: | ---: | ---: |
| 1 | `7d0a2787ba895e84b22e33d3f24b43b6cb576eba` | 122/122 | 13/13 | — | 135/135 |
| 2 | `93c756e89bcc2bc08393fff839dfcdfe5548bc1d` | 134/134 | 13/13 | 12/12 | 80/80 |
| 3 | `e26382402c53f329108be229674d57cb79e73717` | 143/143 | 13/13 | 12/12 | 133/133 |
| 4 | `ce35abb4b6d635e9d6a82cc928c3bf2884f16fa0` | 153/153 | 13/13 | 12/12 | 190/190 |

The shipped and currency checks ran against mock providers in isolated Docker. Chromium captured six routes at 375 px and 1440 px from Stage 2 onward. Some client interactions were checked in simulation. The Stage 4 run restarted the service process. Full-container restart, real-browser upgrades, and below-fold investor rendering were outside that run’s verified coverage. [Verification and reproduction](docs/verification.md) · [Stage 4 verdict](room.json#L18028)

## Delivery time and model usage

The first-to-last seat text interval was **1h 56m 44s**. The sole dispatch preceded Stage 4 acceptance by **1h 57m 03s**. The Band export contains 1,281 events. Input counts include cached input, and a per-run model charge was unavailable. [Full room export](room.json)

| Seat | Input tokens | Cached input tokens | Output tokens |
| --- | ---: | ---: | ---: |
| Coordinator | 7,728,697 | 7,492,608 | 19,656 |
| Implementer | 51,548,555 | 51,087,488 | 180,905 |
| Reviewer | 20,871,559 | 20,481,920 | 98,161 |
| **Total** | **80,148,811** | **79,062,016** | **298,722** |

## Research economy

After the factory run, we tested the accepted Stage 4 revision on the six companies with Stage 4 answer keys in the public mock corpus, at both fixture epochs. Each of the 12 cases started from empty dossier state with the default 80-unit cap. We scored exact selected values with citations served by the mock and checked those citations against the key’s support labels. We counted billed units from the mock call log and repeated the workload from a clean service. The app ran in a loopback-only host environment with Python 3.12 and WebRouter 0.15.0. [Pinned public corpus](https://github.com/band-ai/sf-buildathon-2026/tree/704324580f8ac1f893dc2e0a0339b9b3905e7707/challenges/dossier/web/corpus/sample)

Both passes scored **94/94** expected populated fields and correctly left both expected unknowns blank. The service spent **778 units**, or **8.28 units per correct field**, in each pass. Three peer builds spent 512–681 units for the same 94 correct fields. Our biggest cost was rendered extraction, at 480 units for 160 page renders. The public sample used individual first builds with ordinary provider responses. The organizers score a separate fixed Stage 4 workload. [Official rubric](https://github.com/band-ai/sf-buildathon-2026/blob/main/docs/participant-guide.md#rubric)

In a separate live build, the accepted service took 114.1 seconds and reported 78 units for Runway. It matched four of six core benchmark fields after normalizing the city. Legal name remained unknown, and the service selected the $2 million seed round as total funding. USD parsing and cumulative funding attribution are separate checks. [Live response](dossier-runway.com.json) · [Live comparison](docs/verification.md#live-runway-evidence)

## Reproduce the setup

Use a fresh workspace with this repository at `band-dossier/` and the pinned organizer checkout at `sf-buildathon-2026/`. Prepare the organizer’s Python environment and Chromium, then start rootless Docker. The review runner expects the result checkout to be named `dossier-full-currency`. [Environment setup and shipped checks](docs/verification.md#reproduce-the-organizer-checks)

From the workspace root, create the result checkout and start the host runner in its own terminal.

```bash
dossier_workspace=$(pwd -P)
dossier_result="$dossier_workspace/band-work/dossier-full-currency"
mkdir -p "$dossier_workspace/factory-prep" "$dossier_workspace/band-work/checks"
mkdir "$dossier_result"
git -C "$dossier_result" init -b main
mkdir -m 700 "$dossier_result/.band-continuation-operations"
printf '\n/.band-continuation-operations/\n' >> "$dossier_result/.git/info/exclude"
cp band-dossier/factory-tools/{continuation_operations,review_check,currency_probe,browser_probe}.py \
  "$dossier_workspace/factory-prep/"
DOCKER_HOST="unix:///run/user/$(id -u)/docker.sock" \
  python3 -B "$dossier_workspace/factory-prep/continuation_operations.py" --currency-run serve
```

Use your rootless Docker socket if it differs from the path above. Create a fresh Band room, attach three distinct seats to the empty result checkout, and load their mandates. Rehearse direct mentions and runner calls in a disposable fixture, then fill in the workspace path and seat handles in the dispatch. [Dispatch template](factory-tools/DISPATCH.md)

Run commands from the result root with `python3 -B`, the absolute path to `factory-prep/continuation_operations.py`, and `--currency-run`. The Implementer uses `commit N "message"`. The Reviewer uses `check N FULL_COMMIT_SHA` and `currency N FULL_COMMIT_SHA`, plus `browser N FULL_COMMIT_SHA` from Stage 2 onward. Use `status OPERATION_ID` to read the report for each call. Keep the runner available until the Coordinator posts the final report.
