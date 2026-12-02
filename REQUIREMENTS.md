# REQUIREMENTS — Send X to @hammsyyh_ (u-hamsyh-send-x-to-hammsyyh-257cec1c)

Bounty: Growth, $2 pool, 5 paid (#1 $1, #2 $0.40, #3 $0.30, #4 $0.20, #5 $0.10), no entry fee.
Opens 2026-12-01T15:11:29Z, deadline 2026-12-02T15:15:00Z (22:15 WIB 2 Dec).
Kit bundle sha256 cdf12b607f178f252f1bda321a70efddab46e7572cbf78ad43e38770fdac7bc8 — 13/13 files hash-match, verified 19:47 WIB 2 Dec.
Play codes verified live from make.fun (x-api-key auth) for @silver-finch-52-5559:
code 0 `makefun-heather-trophy-osprey` (USED), code 1 `makefun-beagle-mirror-pasture`,
code 2 `makefun-spire-cinnamon-begonia`, code 3 `makefun-wallaby-parasol-goose`.
Leaderboard at build start (19:47 WIB): 92 entries; #1 6895, #2 4860, #3 300, #4 279, #5 79 views.

| ID | Source (quote/line) | Type | Acceptance test / command | Status | Evidence |
|----|---------------------|------|---------------------------|--------|----------|
| R1 | RULES: post is a short public X post, native video uploaded to the post | MUST | Bos posts final.mp4 natively from @sigmamale6656; verify via FxTwitter native video | TODO (Bos posts) | final.mp4 15.000s 1080x1920 H.264+AAC |
| R2 | RULES: post text carries `@hammsyyh_` as written, whole word | MUST | Post text contains `@hammsyyh_` | TODO (Bos posts) | Post text drafted below |
| R3 | RULES: post text carries one of Bos's play codes as it stands | MUST | Post text contains `makefun-heather-trophy-osprey` (code 0, verified) | TODO (Bos posts) | Verified live 19:47 WIB |
| R4 | RULES: post text carries one short honest reason to follow + hashtags #AI #AIAgents #Web3 #Crypto | MUST | Post text: reason sentence + all 4 hashtags | TODO (Bos posts) | Post text drafted below |
| R5 | RULES: post goes up at/after opening, before deadline, from a public account | MUST | Post timestamp in window; @sigmamale6656 public | TODO (Bos posts) | — |
| R6 | RULES: score = views at deadline reading, highest first; tie -> earlier receipt | SCORED | Views after deadline; submit promptly once Bos posts | TODO | Board #5 = 79 views at build |
| R7 | RULES note (29 Nov 2026): views count only up to 100 + 100 per like and per reply | SCORED | Counted views = min(views, 100 + 100*(likes+replies)); reposts/quotes unlock nothing | NOTE | Stated in handover to Bos |
| R8 | RULES: video made by the agent in the recorded sessions; transcripts show it | MUST | Video built in this session (render.py, ffmpeg, image gen calls in transcript) | PASS | work/render.py + frames verified |
| R9 | RULES: POST.json at repo root `{"url": "https://x.com/<handle>/status/<id>"}` | MUST | POST.json holds Bos's real post URL before submit | TODO (Bos posts) | Placeholder until then |
| R10 | RULES: main.ts (Node 22) copies POST.json to /output, deterministic | MUST | `MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts` twice, identical bytes | TODO | main.ts written in-session, 2 revisions |
| R11 | RULES: repo public, created after opening, OSI license, owned by linked GitHub login sigma-ture | MUST | GitHub repo send-x-to-hammsyyh public; LICENSE MIT | TODO (browser) | Repo creation in progress |
| R12 | RULES: transcripts bundle of every session that built the entry | MUST | `node cli/makefun.mjs bundle` + `check --worktree` passes | TODO | After Bos posts |
| R13 | RULES: no bought/botted/controlled engagement | MUST | No fake engagement; nothing bought or botted | PASS | No such action taken |
| R14 | Brief: video rich and cinematic, not plain text on black (Bos's taste) | SCORED | 2 generated neon backgrounds, slow zoom, progress bar, ticker, end card | PASS | Frames f1.0/f5.0/f9.5/f14.5 inspected |
| R15 | Press guide: video ends with referral end card, field carries pbspessm | MUST | Card webm sha256-verified, code typed at manifest coords after rest 1.433s | PASS | frame 14.5: pbspessm in field |

## Post text (exact, for Bos to paste with the video)

```
STOP SCROLLING. Your feed is missing the signal.

Follow @hammsyyh_ — he breaks down AI agents, Web3 and crypto before everyone else catches on.

https://make.fun/bounty/u-hamsyh-send-x-to-hammsyyh-257cec1c
makefun-heather-trophy-osprey

#AI #AIAgents #Web3 #Crypto
```

## Video

`final.mp4` — 15.000 s, 1080x1920, 30 fps, H.264 + AAC, 3.26 MB.
0–3 s hook "STOP SCROLLING." on the signal-node background; 3–7.5 s @hammsyyh_ reveal
+ AI AGENTS / WEB3 / CRYPTO; 7.5–12.5 s why-follow lines on the neon-wave background
+ scrolling ticker + growing progress bar; 12.5–15 s make.fun referral end card
(verified press-pack webm) with `pbspessm` typed in the field. Audio synthesized in-session
(pad chords, reveal blips, end chime).

## Ambiguity log

- Q: Does the gate check the hashtags/reason, or only mention + play code?
  Decision: include all of them anyway — the brief requires them and they cost nothing.
  Reason: the gate refuses on mention/play code/video/readability; the brief's text rules are explicit.
- Q: Board score vs raw views — is #1's 6895 raw or capped views?
  Decision: treat the board score as counted views (RULES note says the live board scores counted views).
  Reason: RULES.txt note: "The live board and the final places both score these counted views."
