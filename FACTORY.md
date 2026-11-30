# Band factory

One human dispatch started the Dossier build on November 22, 2026. Three Codex seats planned, implemented, and independently accepted four stages. The first-to-last seat text interval was **1h 56m 44s**. The Reviewer rejected the first candidates for Stages 1 and 4 after their shipped checks passed. The Implementer fixed both, and the Coordinator advanced on the replacement commits. The four stage folders hold the accepted run’s output. [Human dispatch](room.json#L80) · [Run closeout](room.json#L18136) · [Verification](docs/verification.md)

| What to inspect | Evidence |
| --- | --- |
| What the factory delivered | Four standalone services, ending at `ce35abb` with **153/153** shipped and **190/190** independent checks |
| What made review independent | The Reviewer planned probes from the requirements, checked an exact Git commit, and sent a separate verdict |
| A rejection that changed the build | Stage 1 reported `ready` without a successful exact-domain search. The fix passed both recovery and sustained-refusal probes. [Rejection](room.json#L5809) · [Acceptance](room.json#L6806) |
| What the service cost to run | **8.28** mock units per correct field on the public comparison. The separate live Runway build reported **78** units and matched **4/6** core fields after normalizing the headquarters name. |
| Where to start a new run | [Reproduce the setup](#reproduce-the-setup) · [Adapt the factory to another project](#adapt-the-factory-to-another-project) |

## Seats and handoffs

| Seat | Band identity | Model and effort | Responsibility |
| --- | --- | --- | --- |
| [Coordinator](mandates/coordinator.md) | `@frankzhu94/coordinator` | `gpt-6.2-sol`, medium | Open the current spec, number its requirements, deliver the handoffs, and advance on acceptance |
| [Implementer](mandates/implementer.md) | `@frankzhu94/implementer` | `gpt-6.2-sol`, medium | Own the current stage’s code, Dockerfile, and run instructions. Send a candidate commit and pause edits. |
| [Reviewer](mandates/reviewer.md) | `@frankzhu94/reviewer` | `gpt-6-astra`, high | Design independent probes, verify the named commit, and decide whether it is ready to advance |

The Coordinator sent each seat the full current spec, numbered requirements, assignment, paths, and verification instructions. Long handoffs used numbered parts with a direct mention in each. The full context made each handoff usable when Band woke the recipient for a new turn. The Implementer built while the Reviewer designed probes. Stage 4 gives a clear example. The Reviewer posted a plan covering all 73 ledger items before the Implementer submitted the first candidate. [Stage 4 handoff](room.json#L13919) · [Review plan](room.json#L15208) · [Candidate](room.json#L15844)

The Implementer’s `CANDIDATE` message names a full commit. The Coordinator assigns review of that revision, and the Reviewer returns `ACCEPT` or `REJECT` with the same commit ID and supporting results. On rejection, the findings go back to the Implementer with their requirement IDs. Review starts again on the replacement commit. On acceptance, the Coordinator freezes the folder, copies it forward, and opens the next spec. The mandates give the Coordinator a stop condition after three reject rounds on the same required item. Both rejections in this run cleared on the next candidate. [Coordinator mandate](mandates/coordinator.md) · [Reviewer mandate](mandates/reviewer.md) · [Stage 2 handoff and Stage 1 freeze](room.json#L6938)

## Design choices and costs

### One writer, one reviewer, one shared checkout

The Coordinator controls sequencing. The Reviewer decides acceptance. The Implementer owns product changes. The shared result checkout lets each seat reference the same Git history and send a candidate straight to review. The cost is serialization. The Implementer stops editing while the Reviewer checks a candidate, and multiple concurrent writers would need a different checkout and integration policy. In this run, the Reviewer designed probes in scratch space while the Implementer wrote the service. [Seat mandates](mandates/) · [Stage 4 review plan](room.json#L15208)

### Use Git commits as the handoff boundary

A green report is useful only for the revision it checked. The host runner requires a clean checkout at the full candidate SHA before and after checks. It limits Git commits to the requested stage, rejects an earlier-stage commit once a later folder exists, and checks that earlier folders have no pending changes. The Coordinator is responsible for preserving the accepted trees and advances only on matching reports. The queue records operations and their outputs. The room records the decisions. This gives a replacement candidate a clear review trail and costs another check cycle each time the candidate changes. [Host runner](factory-tools/continuation_operations.py) · [Stage 4 replacement verdict](room.json#L18028)

Each stage contains a full service, including its own Dockerfile and `RUN.md`. Copying forward duplicates code and documentation. It also lets another team build an earlier stage independently and compare it directly with the revision the Reviewer approved. Each stage directory in this package matches its accepted Git tree. [Accepted revisions](docs/verification.md) · [Stage 4 run instructions](stage-4/RUN.md)

### Prepare the tools before dispatch

A host process exposes a filesystem queue for stage commits and three fixed review commands. The seats can request those operations without waiting for a person to approve each Git or Docker command. The runner serializes requests and writes reports under `band-work/checks/`. The review tools use rootless Docker and an internal network for the running service, mock providers, and probes. Image builds happen before the runtime network is attached. [Runner operations](factory-tools/continuation_operations.py) · [Review environment](factory-tools/review_check.py)

The queue relies on the host account and filesystem permissions. Anyone with queue write access can submit a request. The Band protocol assigns seat responsibilities and governs acceptance. Keep the runner and organizer kit outside the result checkout and use a disposable workspace for rehearsals. The operator prepares the environment before dispatch. The room export records the single human text message that started the accepted run. [Dispatch preparation](factory-tools/DISPATCH.md) · [Room export](room.json)

### Preserve evidence before it is needed

The first dispatch required the service to keep the original evidence behind a dossier, including page versions and provider claims omitted from the public response. Later stages depend on that history for competing candidates, migration, and independent source origins. The Reviewer made this concrete with two builds whose public dossiers matched but whose underlying evidence differed. Repeated imports into a separate scratch service preserved the original and unused evidence, metadata, and build timing, outcome, and spend. Each build used one mock unit. Import made zero provider calls. Retaining a richer audit record also increases what must survive transfers and what must be scrubbed. That cost showed up in the first rejection. [Evidence review plan](room.json#L2640) · [Stage 1 verdict](room.json#L5809)

## A rejection from dispatch to acceptance

### Stage 1 exact-domain search and audit scrubbing

The first candidate, `8a4c36b`, passed all 122 shipped Stage 1 checks. The Reviewer’s independent probes found two failures. After five free HTTP 429 responses to the exact-domain query, the implementation switched to a different search, spent 15 units, and reported `ready` without a successful exact-domain search. A second probe found that a three-character synthetic credential survived audit scrubbing in the diagnostic metadata. [First candidate](room.json#L4823) · [Rejected verdict](room.json#L5809)

| November 22, 2026, UTC | Room evidence |
| --- | --- |
| 08:22:52 | The human dispatch starts the run. [Dispatch](room.json#L80) |
| 08:47:29 | The Implementer submits `8a4c36b`. [Candidate](room.json#L4823) |
| 08:52:49 | The Reviewer rejects it on ledger items R14 and R19. [Verdict](room.json#L5809) |
| 08:56:31 | The Implementer submits `7d0a278` with both corrections and targeted verification. [Replacement](room.json#L6278) |
| 09:00:02 | The Reviewer accepts the replacement, 7m 13s after the rejection. [Acceptance](room.json#L6806) |
| 09:00:55 | The next handoff records Stage 1 as frozen and begins Stage 2. [Handoff](room.json#L6938) |

The fix keeps retrying the exact query within the applicable time and budget, and starts supplemental searches only after an exact-query success. It also removes nonempty literal provider keys from diagnostic and metadata values. The independent retest recovered on the sixth exact attempt, reported `ready`, and spent one unit. A sustained refusal case ended `failed` after 19 exact-query refusals at zero units. The scrubbing probes removed synthetic credentials of several lengths and preserved the audit schema and the ordinary text used in those fixtures. The replacement passed **122/122** shipped checks, **13/13** currency cases, and **135/135** independent checks, including 28 targeted additions. [Fix commit](https://github.com/Xuefeng-Zhu/band-dossier/commit/7d0a2787ba895e84b22e33d3f24b43b6cb576eba) · [Retest results](room.json#L6806)

### Stage 4 batch validation

The first Stage 4 candidate `0f1ed81` passed **153/153** shipped checks, **13/13** currency cases, and **12/12** Chromium captures. Independent review found that a number, boolean, null, or object in `domains` went through hostname normalization and returned HTTP 422. The inherited contract says the wrong JSON type returns HTTP 400. The Stage 4 exception for a noninteger `budget_units` still returns 422. Four independent assertions failed, so the Reviewer rejected the revision. [Candidate](room.json#L15844) · [Rejection](room.json#L16850)

The patch added a two-line string-type check after list and size validation and before hostname normalization. The Reviewer checked the HTTP 400 response, the remaining HTTP 422 cases, authentication and idempotency precedence, retry with a previously failed key, unchanged exported state, and zero provider calls for rejected writes. The final `ce35abb` verdict passed **190/190** independent checks. The interval from rejection to acceptance was 7m 15s. [Fix commit](https://github.com/Xuefeng-Zhu/band-dossier/commit/ce35abb4b6d635e9d6a82cc928c3bf2884f16fa0) · [Replacement handoff](room.json#L17332) · [Final verdict](room.json#L18028)

## Accepted stages and verification limits

| Stage | Accepted revision | Shipped checks, cumulative | USD currency | Chromium captures | Independent checks |
| --- | --- | ---: | ---: | ---: | ---: |
| 1 | `7d0a2787ba895e84b22e33d3f24b43b6cb576eba` | 122/122 | 13/13 | — | 135/135 |
| 2 | `93c756e89bcc2bc08393fff839dfcdfe5548bc1d` | 134/134 | 13/13 | 12/12 | 80/80 |
| 3 | `e26382402c53f329108be229674d57cb79e73717` | 143/143 | 13/13 | 12/12 | 133/133 |
| 4 | `ce35abb4b6d635e9d6a82cc928c3bf2884f16fa0` | 153/153 | 13/13 | 12/12 | 190/190 |

Stages 2 and 3 were accepted on their first candidates. Stage 2 review covered rendered evidence, candidate selection, predecessor import, and client behavior. Stage 3 added temporal and migration checks and process persistence. The final Stage 4 independent total covers 49 API, 19 provider and budget, 25 migration, 19 active and idle process restart, 28 archived-client simulation, 6 concurrency and audit, and 44 focused validation assertions. [Stage 2 verdict](room.json#L10960) · [Stage 3 verdict](room.json#L13811) · [Stage 4 verdict](room.json#L18028)

The shipped checks ran in isolated Docker with mock providers. The currency probe exercises both served-page evidence and provider research, including valid USD amounts alongside explicit foreign-currency amounts. Chromium captured six routes at 375 px and 1440 px, checking labels, overflow, and sampled visible focus. Archived-client simulations covered cases such as reversed responses and same-key retries. These checks support different claims about the code. [Verification](docs/verification.md) · [Currency probe](factory-tools/currency_probe.py) · [Browser probe](factory-tools/browser_probe.py)

The restart probe killed and relaunched the service process with two active batch builds. Each had paid one unit and held three more pending. Both ended in a terminal failed state with four units retained per build, and unrelated state survived. Within this run, full-container restart, browser replacement during upgrade, below-fold investor rendering, live-provider behavior, CPU use, and peak memory remained unverified. [Stage 4 verdict](room.json#L18028)

## Delivery time and model usage

The interval from the sole human dispatch to Stage 4 acceptance was **1h 57m 03s**. The first-to-last seat text interval was **1h 56m 44s**, the room clock used for the competition tiebreak. The 1,281 exported events include seat messages and tool activity. The counters below are cumulative for each seat session. Input counts include cached input. A per-run monetary charge was unavailable. [Room export](room.json) · [Official rubric](https://github.com/band-ai/sf-buildathon-2026/blob/main/docs/participant-guide.md#rubric)

| Seat | Input tokens | Cached input tokens | Output tokens |
| --- | ---: | ---: | ---: |
| Coordinator | 7,728,697 | 7,492,608 | 19,656 |
| Implementer | 51,548,555 | 51,087,488 | 180,905 |
| Reviewer | 20,871,559 | 20,481,920 | 98,161 |
| **Total** | **80,148,811** | **79,062,016** | **298,722** |

## Research economy

### What drove the cost

The accepted Stage 4 starts with an exact-domain lite search. It queues new URLs for rendering, follows canonical originals, and issues additional queries to fill evidence gaps or investigate more competing sources. URL deduplication avoids some repeated requests. The service renders each queued group of pages before reassessing what the evidence supports. Rendering costs three mock units per URL and gives the service browser-visible text for candidate extraction and origin attribution. The strategy favors gathering original page evidence early, with fewer opportunities to skip marginal pages inside each group. [Stage 4 gathering code](stage-4/research.py#L348) · [Organizer page-text requirement](https://github.com/band-ai/sf-buildathon-2026/blob/704324580f8ac1f893dc2e0a0339b9b3905e7707/challenges/dossier/spec/stage-2.md#page-text)

### Matched public workload

After the accepted run, we exercised `ce35abb` and three peer Stage 4 builds on the six companies with answer keys at both public mock epochs. Each build started from a reset service and mock, with the same fixture clock and the default 80-unit cap. We required exact selected values and quoted text served by the cited provider at the cited URL. We checked each selected value against the key’s support labels. The denominator includes the 94 expected non-null fields. We checked the two expected unknowns separately. [Pinned public corpus and key](https://github.com/band-ai/sf-buildathon-2026/tree/704324580f8ac1f893dc2e0a0339b9b3905e7707/challenges/dossier/web/corpus/sample)

| Stage 4 build | Mock units | Correct fields | Units per correct field |
| --- | ---: | ---: | ---: |
| [Saharsh’s Dossier factory](https://github.com/itssaharsh/dossier-factory/commit/5e5e45ebd147021a2e46a0ce566c98a98bf68ef0) | 512 | 94/94 | 5.45 |
| [DarkestFactory](https://github.com/Rebell-Leader/double-blind-factory/commit/1e603b16eb98c23cafa1741bdc543d92ddfec8e6) | 657 | 94/94 | 6.99 |
| [Lights Out](https://github.com/zeyusuntt/lights-out/commit/a7228733bd425af053de0063ec2a3fc1ef68d873) | 681 | 94/94 | 7.24 |
| **Dossier, this repository** | **778** | **94/94** | **8.28** |

We ran the same 12 cases twice per build. Both passes matched for per-case grades and billed units, and every service total matched its provider log. The post-run services ran as isolated host processes on a loopback-only network with Python 3.12.16. Lights Out used its WebRouter 0.12.0 pin. The other builds used WebRouter 0.15.0. This workload covers individual first builds and ordinary provider responses. The organizer’s scored workload and strategy benchmark are separate. [Official rubric](https://github.com/band-ai/sf-buildathon-2026/blob/main/docs/participant-guide.md#rubric)

Our 778 units consisted of **480 for 160 rendered extracts**, **250 for ten research jobs**, and **48 for lite search**. Compared with Lights Out, we spent 219 more units on renders and saved 122 on search and research, for a net cost of 97 more units at the same accuracy. Rendered extraction accounted for about **62%** of our spend. An experiment for another run is to render smaller groups and reassess whether the current evidence settles the field or warrants another fetch. Compare candidate coverage, lineage, provider recovery, and cost for both versions on the same workload.

### Live result

The separate live Runway build reached `ready` in **114.1 seconds** and reported **78** units. It matched **4/6** core fields after normalizing the headquarters name. Legal name remained unknown, and the service selected the $2 million seed round as cumulative funding. Currency parsing, distinguishing rounds from cumulative funding, and identifying the right company call for separate checks. A matched set of live companies would show whether cheaper gathering preserves those kinds of accuracy. [Live response](dossier-runway.com.json) · [Live comparison](docs/verification.md#live-runway-evidence)

## Follow-up experiments

The experiments archived in PR #2 began after the Reviewer accepted Stage 4 at `ce35abb` on November 22, 2026. They tested ideas for later factory runs. [PR #2 archive](https://github.com/Xuefeng-Zhu/band-dossier/pull/2) · [Accepted run verdict](room.json#L18028)

- **End the turn when waiting for a handoff.** In Run 1, the Reviewer waited inside an active turn and the review request stayed queued, even though the candidate passed 122/122 shipped checks. In Run 2, the Reviewer ended its turn after preparing probes and received the later review request. This illustrated why the accepted factory already used that rule. [Run 1 notes](https://github.com/Xuefeng-Zhu/band-dossier/blob/50ccde7f03310d0dfb79a1ef7d3b3b6fcf7e80bf/runs/run-01/NOTES.md#L32-L43) · [Run 2 notes](https://github.com/Xuefeng-Zhu/band-dossier/blob/50ccde7f03310d0dfb79a1ef7d3b3b6fcf7e80bf/runs/run-02/NOTES.md#L18-L27)
- **Test company identity on the live web.** Run 9 improved to 12/15 on its chosen live check set, while its Runway build from the same commit matched 1/6 fields. Include companies with namesakes and source pages that quote executives from other firms. [Run 9 notes](https://github.com/Xuefeng-Zhu/band-dossier/blob/50ccde7f03310d0dfb79a1ef7d3b3b6fcf7e80bf/runs/run-09/NOTES.md#L65-L72)
- **Replay the same evidence when a result regresses.** Run 13 fed saved provider responses into both revisions to determine which field changes came from the code. Replay resolved those comparisons without repeat live builds. [Run 13 notes](https://github.com/Xuefeng-Zhu/band-dossier/blob/50ccde7f03310d0dfb79a1ef7d3b3b6fcf7e80bf/runs/run-13/NOTES.md#L81-L87)

## Reproduce the setup

Use a fresh workspace with this repository at `band-dossier/` and the pinned organizer checkout at `sf-buildathon-2026/`. Prepare the organizer’s Python environment and Chromium, then start rootless Docker. The `--currency-run` mode expects the result checkout to be named `dossier-full-currency`. [Environment setup](docs/verification.md#reproduce-the-organizer-checks) · [Dispatch template](factory-tools/DISPATCH.md)

Return to the workspace root after configuring the organizer checkout. Create the result checkout and start the runner in its own terminal.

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

Use your rootless Docker socket if it differs from the path above. Create a fresh Band room, attach three distinct seats to the empty result checkout, and load the published mandates. Use the room’s actual seat handles and the new absolute workspace path in the dispatch. [Mandates](mandates/) · [Dispatch](factory-tools/DISPATCH.md)

Run seat commands from the result root. Prefix each with `python3 -B`, the absolute path to `factory-prep/continuation_operations.py`, and `--currency-run`.

| Operation | Caller | What to check |
| --- | --- | --- |
| `commit N "message"` | Implementer | The commit contains the current stage changes and its full SHA appears in the next candidate handoff |
| `check N FULL_COMMIT_SHA` | Reviewer | The report is completed and isolated. Its revision and claimed stage match the handoff. |
| `currency N FULL_COMMIT_SHA` | Reviewer | All 13 Dossier currency cases pass on the candidate revision |
| `browser N FULL_COMMIT_SHA`, Stage 2 onward | Reviewer | The candidate’s report and captures cover both required widths |
| `status OPERATION_ID` | Any seat | The completed operation has the expected outcome and report path |

Keep the runner available until the Coordinator posts the final report. Use a separate rehearsal room and disposable checkout to confirm direct mentions and the actual Reviewer’s access. Exercise a known-good fixture and a regressed fixture. Check that the reports name each exact commit and that the regression produces a rejection. Give the accepted run its own fresh room and result checkout. [Rehearsal instructions](factory-tools/DISPATCH.md)

## Adapt the factory to another project

Keep the three seat mandates and the handoff protocol. Replace the product spec, numbered ledger, and verification operations. The runner in this repository is configured for Dossier. Its track name, checkout paths, stage range, fixtures, report commands, and supplemental probes need to match the new project. The record to preserve stays the same: the staged specs, one product tree per acceptance, a matching report and verdict for each revision, and a room export connecting decisions to commits. [Mandates](mandates/) · [Runner configuration](factory-tools/continuation_operations.py)

1. **Define delivery boundaries.** Write one spec for each increment and list the runnable artifact that must exist at acceptance. The Coordinator opens the next spec only when the current tree is accepted and frozen.
2. **Choose independent checks.** Give the Reviewer the spec and the rules for a passing report. Include known-good and known-bad rehearsal cases. Keep supplemental checks in reviewer scratch space or host-owned tooling so the Implementer’s product commit cannot change acceptance criteria.
3. **Configure the host operations.** Bind the commit operation to the current stage path. Wire the check operation to the new project’s build and verification command. Have each check report its exact input revision and result.
4. **Rehearse the full loop.** Send a test handoff, commit a fixture, check it, issue a verdict, and repeat on a fix. Verify that a wrong revision or work outside the active stage is rejected by the runner.
5. **Start fresh and measure.** Record dispatch and verdict times, model usage, any operator action, and domain-specific cost and correctness. Export the full room after the final report.

For example, on a staged file-import service, the first increment could accept an uploaded file and return a preview. The next could add atomic import and duplicate handling. The Reviewer would replace the Dossier currency probe with malformed-row, duplicate, and partial-failure fixtures. The Coordinator would still number the requirements, the Implementer would still propose a full SHA, and the Reviewer would still verify the exact revision before the next stage opens.
