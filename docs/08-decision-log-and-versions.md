# Decision log and version history

This document records decisions actually made in the owner conversation and what the repository can currently do as of version 0.1.2. A decision marked **planned** is not an implemented feature. The local `data/` folder is excluded from Git, so private work records, uploaded assets, and generated media are not part of a repository version. Earlier planning documents are historical snapshots; use this log for the latest confirmed decisions and limits.

## Product and operating decisions

| Area | Decision | Status and reason |
|---|---|---|
| Owner | Tanish is the public voice, backed by ExpandR. English is the first language. | Confirmed by owner. The brand may appear in both personal and company contexts. |
| Goal | Start as Tanish's personal content tool for inbound enquiries and personal branding. | Confirmed by owner. It is not yet a multi-user product. |
| Initial buyer | Prioritize local service businesses that need websites and follow-up systems. | Confirmed by owner. Coaches, clinics, law and real estate businesses, creators, and smaller agencies remain possible later audiences. |
| Offers | Show modern sites, automations, AI agents, workflows, and tools that ExpandR can deliver. | Confirmed by owner. Do not claim a client result without evidence. |
| Platforms | Instagram and X first; Facebook and YouTube later. | Confirmed by owner. Account handles and types have not been supplied. |
| Content style | Prefer behind-the-scenes and screen-led content, with limited face appearances. | Confirmed by owner. Tanish is comfortable appearing on camera. |
| Time and budget | Allow up to 10 hours per week for capture; assume no extra spend beyond ChatGPT Plus. | Confirmed by owner. ChatGPT Plus is not an OpenAI API budget. |
| Owner inputs | Tanish supplies chosen assets, recordings, ideas when needed, and approvals. The system asks for asset *types* and exact shots, setup, framing, and narration. | Confirmed by owner. Never assume that an internal screen or demo is cleared for public use. |
| Research | Repeatedly inspect relevant founders, builders, and agencies, record exact sources and access gaps, and adapt useful approaches into original content experiments. | Confirmed by owner. Public engagement does not establish leads or sales. Website observations do not establish social post performance. |
| Strategy | Keep a dated strategy journal linked to research and recorded outcomes. Make bounded experiments rather than claiming a proven pattern from one example. | Confirmed direction; the app can propose strategy entries. Platform metrics are not connected. |
| Video gate 1 | Prepare a rough timeline and proposed shot order before the full edit. Tanish approves that version or requests changes in the dashboard. | Confirmed by owner and implemented in the app. |
| Video gate 2 | After the approved timeline, make the finished render and present the exact caption, account, and posting time for separate approval. | Confirmed by owner and implemented as a review record. Approval alone does not currently publish. |
| Editing | Use local tooling to transcribe, cut, caption, normalize, and export footage. DaVinci Resolve is available locally but direct Resolve control is not verified. | Local worker implemented. Do not describe Resolve automation as connected. |
| Publishing and tracking | Eventually automate after final approval and collect platform results. | Planned. No Instagram or X connection, automatic publishing, or automatic metrics import is implemented. The calendar and outcome records are manual. |
| Review location | Keep review and approval steps inside the local dashboard. | Confirmed by owner and implemented for current video and text review flows. |
| Hosting | Run the app on localhost with workspace files on this computer. | Implemented. Scheduled research and video jobs run only while the local server is running. |
| Web Analytics | Include Vercel's page-visit script for a future hosted deployment. | Script integrated in 0.1.2 and skipped on localhost. Vercel project activation and a working deployment are still required. This is not social analytics. |

## Architecture and implementation decisions

| Choice | Reason and present limit |
|---|---|
| Node server with a browser dashboard and JSON workspace store | Keeps the personal tool simple and local under the zero-extra-spend constraint. It is not a hosted service or multi-user database. |
| Research worker using a signed-in local Codex CLI and installed skill instructions | Allows research synthesis without adding an API key. It checks saved public HTTPS pages, records failures, and creates at most two recording briefs per changed input. It cannot reliably read every Instagram or X feed. |
| Separate source scout automation | Searches for accessible social examples and should save direct observations in the app. When the app is closed, those observations cannot be saved. This is a known operational gap. |
| FFmpeg/ffprobe and local transcription for media | Provides an automated rough cut and captioned export with the available machine. The video worker caches transcripts by source hash. Exact asset choice remains with Tanish. |
| Version-bound approvals | Edits invalidate the relevant approval so a changed timeline, render, or draft cannot inherit an earlier decision. |
| Ignore `data/`, test artifacts, and pilot media in Git | Prevents private work records and footage from being published with source code. Repository versions contain code and documentation only. |

## Actual repository versions

| Version | Commit | Contents |
|---|---|---|
| 0.1.0 | `adbebb7` | First and only historical source commit: local dashboard, research and video workers, review flows, tests, and planning documents. The earlier planning and implementation steps happened before this initial commit and cannot be reconstructed as genuine Git versions. |
| 0.1.1 | Documentation commit after `adbebb7` | Records owner decisions, current capabilities and limits, and the real version history. Updates the package version; no application behavior changes. |
| 0.1.2 | Analytics integration commit after 0.1.1 | Adds Vercel Web Analytics script loading on hosted domains and documents its deployment requirements. Local app behavior is unchanged. |

Future updates should use a separate commit with a clear reason, verification result, and the decision that changed. Tag each released version, and publish tags in order. Do not rewrite published history to manufacture earlier versions.
