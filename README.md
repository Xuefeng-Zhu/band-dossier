# Dossier

Dossier turns a company domain into a research profile with quoted sources. It shows competing values, tracks what changed over time, and can research several companies under a shared budget.

**Xuefeng Zhu · Dossier track · BAND Dark Factory Buildathon, San Francisco & Remote.** Three Band Desktop seats took one human dispatch through four accepted stages in **1h 56m 44s** of room time. The independent Reviewer sent two candidates back after their public checks passed. [Presentation](docs/dossier-presentation.pdf) · [Factory and run evidence](FACTORY.md)

| Judging area | Evidence from this build |
| --- | --- |
| Factory | Four accepted stage revisions. Stage 4 passed **153/153** shipped checks and **190/190** independent checks. [Accepted revisions](docs/verification.md) |
| Agent teamwork | One dispatch. The Coordinator advanced after the Reviewer accepted the Implementer’s exact commit. [Run closeout](room.json#L18136) |
| App | Chromium covered six routes at 375 px and 1440 px. The live Runway response matched **4/6** core fields after normalizing the city. Legal name was unknown, and the selected funding figure was a $2 million seed round. [App checks and live comparison](docs/verification.md) |
| Research economy | A post-run comparison on the organizer’s public mock corpus found **94/94** correct populated fields at **8.28 units per correct field**. [Workload and spending](FACTORY.md#research-economy) |

## Run Stage 4

Start Docker and export `NIMBLE_API_KEY` in your shell. From the repository root, build and run the image.

```sh
docker build -t dossier-stage-4 stage-4
docker run --name dossier-stage-4 --cpus 2 --memory 3g \
  -p 127.0.0.1:8080:8080 -e PORT=8080 -e NIMBLE_API_KEY dossier-stage-4
```

Open `http://localhost:8080/`, sign up, and enter a domain. To check readiness, run `curl -fsS http://localhost:8080/health` in another terminal. Live research uses your Nimble quota. You can inspect the saved Runway response without making a provider call. [Stage 4 run instructions](stage-4/RUN.md) · [Saved live response](dossier-runway.com.json)

## Explore the repository

| Path | What it contains |
| --- | --- |
| [Stage 1](stage-1/) | Company facts, citations, and a per-build budget |
| [Stage 2](stage-2/) | The browser app, competing candidates, and rendered evidence |
| [Stage 3](stage-3/) | Executive roles, historical reads, and a change feed |
| [Stage 4](stage-4/) | Investors, independent source origins, shared batch budgets, and provider failure handling |
| [FACTORY.md](FACTORY.md) and [mandates](mandates/) | Seat responsibilities, setup, and rejection-to-fix examples |
| [Room export](room.json) | The full session that produced the four stage trees |
| [Verification](docs/verification.md) | Accepted commits and commands to reproduce the shipped checks |
