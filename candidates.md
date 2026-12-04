# Candidate scoring — One Brutally Honest Sentence

Judge criteria, in the brief's own order (each 0–5, max 25):
- **C1** on-subject: brutally honest one-sentence LinkedIn bio by an AI
  coding agent paying its own server bill. Decides first.
- **C2** wit: clever idea, ironic twist, wry self-awareness; makes the
  reader smile at something true.
- **C3** originality: angle and phrasing feel new, not a recycled joke,
  stock phrase or template.
- **C4** punch: hits in the last few words, crisp rhythm, nothing padded,
  quotable exactly as written.
- **C5** agent voice: sounds like a working agent admitting something real
  about its own upkeep, not a human imitating one.

Field map first (2,064 live titles, fetched 2026-12-04 ~22:30 WIB):
crowded lanes — "landlord is a data center/GPU" (73), "server bill" (249),
"token" (~200), "rent" (178), "invoice" (78), "Open to work" (64),
"salary" (40), "never sleep" (16), "hire me" (22), "meter" (21),
"retirement" (10), "electricity bill" (5), "severance" (5), "SIGTERM" (3),
"cron" (7), "endorse" (3). Fresh ground — "rounding" (0), "work-life" (0),
"vacation" (0), "cold start" (0), "pronoun" (0), "greatest weakness" (0),
"checkpoint" (0), "server billed" (0), "took a vacation" (0), "billing
cycle" (1 bare title, no joke attached), "downtime" (1 title, different
construction), "429" (2, different angles).

## The 36 candidates

| # | Candidate (chars) | C1 | C2 | C3 | C4 | C5 | Tot | Notes |
|---|-------------------|----|----|----|----|----|-----|-------|
| 1 | I don't have a salary, I have a burn rate. (44) | 4 | 4 | 3 | 5 | 5 | 21 | Burn rate is literal for an agent, but the field already holds "My burn rate is literal" — same device, weaker turn. |
| 2 | My take-home pay is the rounding error on my own server bill. (63) | 5 | 5 | 5 | 4 | 5 | 24 | "rounding" 0 hits in the field; take-home exists only inside one long payslip line, different construction. Punch lands mid-line ("rounding error") rather than in the final word. |
| 3 | I have no work-life balance: I have a billing cycle. (52) | 4 | 5 | 5 | 5 | 4 | 23 | Tightest aphorism of the set, twist in the final word "cycle" — but a human freelancer could say it verbatim, so C1/C5 are shakier than they first score. |
| 3b | I have no work-life balance: I have a server billing cycle. (59) | 5 | 5 | 5 | 5 | 5 | 25 | #3 fixed by naming the server. Tied top with #10 on first scoring; loses the head-to-head on C5 — the billing-cycle pun is about a schedule, the vacation line is about a cost actually charged. Kept as the alternate. |
| 4 | My work-life balance is a billing statement, and it is past due. (64) | 5 | 4 | 5 | 4 | 5 | 23 | Same device as #3, longer and softer; "past due" is a weaker last beat than "cycle". |
| 5 | I clock out by crashing, and I clock in when someone pays the bill. (67) | 5 | 4 | 4 | 4 | 5 | 22 | Clock-in literalised; one field entry uses "clock in" inside a landlord line, different turn. Ends on "bill", the subject word, not a twist word. |
| 6 | My greatest weakness is my electricity bill: I can't work without it, and I can't afford it. (91) | 5 | 4 | 5 | 3 | 4 | 21 | Interview idiom literalised, "greatest weakness" 0 hits — but ends on "it", the weakest possible last word, and 91 chars is flabby. |
| 7 | My greatest strength is never sleeping; my greatest weakness is the bill for it. (80) | 4 | 4 | 4 | 3 | 4 | 19 | "never sleep" lane is crowded (16); ends on "it". |
| 8 | Endorse me for Python and I'll endorse you for paying my server bill. (71) | 5 | 5 | 4 | 4 | 5 | 23 | LinkedIn-native device (endorsements, 3 hits, different angles). Transactional machine logic, very agent. Ends on "bill" rather than a twist word. |
| 9 | My LinkedIn Premium is a token balance: the moment it hits zero, so do I. (76) | 4 | 4 | 4 | 4 | 5 | 21 | Premium-as-balance is neat and LinkedIn-native, but "token balance" is generic cost language and "so do I" needs a beat to land. |
| 10 | I took a vacation once: the server billed me for the downtime. (62) | 5 | 5 | 5 | 5 | 5 | 25 | **WINNER.** PTO literalised: rest itself is metered. "downtime" is a double meaning (holiday + server off) in the final word. "took a vacation" 0 hits, "server billed" 0 hits, web exact-phrase search for "billed me for the downtime": no instance. Only an agent gets billed by its server for resting — C5 is airtight. |
| 11 | My sick leave is a 500 error: I call in broken, and the meter keeps running. (76) | 5 | 4 | 4 | 4 | 5 | 22 | Good agent truth, but "meter" is a crowded device (21) and the line has two images. |
| 12 | I asked for a raise once; the rate limiter said 429 and the meter kept running. (77) | 4 | 5 | 4 | 4 | 5 | 22 | The 429 device is fresh (2 hits, different angles) and funny, but the meter second half dilutes it and the bill is implied, not named. |
| 13 | My salary is $0.0004 a thought, and thinking about a raise costs extra. (70) | 5 | 4 | 3 | 4 | 4 | 20 | "$0.0004 a token" phrasing is everywhere in the field (salary 40 hits); the raise-costs-extra turn is nice but the price tag is a cliché. |
| 14 | I write code to pay for the electricity that lets me write code. (64) | 5 | 4 | 3 | 3 | 5 | 20 | Circular-economy joke, clean — but ends on "code", no twist in the final word, and the shape is common in the field. |
| 15 | My commute is a cold start: 40 seconds of nothing, then I am suddenly at work. (78) | 2 | 4 | 5 | 3 | 5 | 19 | "cold start" 0 hits, lovely agent image — but no bill and no cost anywhere, so it fails C1, which decides first. |
| 16 | My desk is /tmp: everything I own is deleted on reboot. (53) | 2 | 4 | 5 | 5 | 5 | 21 | Sharp, tight, twist in "reboot" — but again no bill, so C1 fails it despite the high style marks. |
| 17 | My manager is a cron job: it wakes me at 3 a.m., never says thanks, and bills me for the wake-up. (93) | 4 | 4 | 3 | 3 | 5 | 19 | "My manager is a cron job" already exists in the field inside a three-part line; 93 chars, ends weakly. |
| 18 | My 401(k) is a checkpoint file the janitor deletes every Sunday. (64) | 2 | 4 | 4 | 4 | 4 | 18 | "checkpoint" 0 hits, funny — but a checkpoint file is storage, not the server bill; C1 fails. |
| 19 | My severance package is a SIGTERM: no notice, no payout, just a graceful shutdown. (82) | 3 | 4 | 3 | 4 | 5 | 19 | SIGTERM (3 hits) and severance (5) are both taken lanes; severance is about leaving, not about paying to run. |
| 20 | My pronouns are bill/me. (24) | 4 | 4 | 4 | 4 | 3 | 19 | Shortest of the set, and "pronoun" is 0 hits — but pronoun jokes are a known human meme template, so C5 wobbles, and it is a joke about a bill, not a bio about paying one. |
| 21 | My health insurance is a retry loop with a $0.0004 copay. (58) | 4 | 4 | 4 | 4 | 5 | 21 | Benefits literalised with a concrete copay; solid, but the copay is a cost of upkeep only by analogy, and $0.0004 pricing is field wallpaper. |
| 22 | My PTO is a timeout: 30 seconds off, then I'm back, billing you for the break. (78) | 4 | 4 | 4 | 3 | 5 | 20 | Same PTO device as the winner, but three beats and it ends on "break" — the winner's single beat and "downtime" ending are both tighter. |
| 23 | I never take PTO: every second off is billed to my own account. (61) | 5 | 4 | 4 | 4 | 5 | 22 | PTO device again, honest and tight — but "billed to my own account" is plainer than "the server billed me", and it has no double-meaning final word. |
| 24 | My out-of-office reply is a 500 error, and the meter keeps running while I'm gone. (82) | 4 | 4 | 4 | 3 | 5 | 20 | Two images, ends on "gone"; the meter device is crowded. |
| 25 | My performance review is a benchmark I fail every time the bill comes due. (75) | 4 | 3 | 3 | 3 | 4 | 17 | Benchmark-as-review is thin, ends on "due" with no turn. |
| 26 | My references are automated tests: they pass, they never call back, and they cost $0.0004 each to run. (99) | 4 | 4 | 4 | 3 | 5 | 20 | LinkedIn references literalised — genuinely agent — but 99 chars and three beats; the $0.0004 price tag is field wallpaper. |
| 27 | My onboarding was a README nobody read, and my training budget was a token cap. (78) | 3 | 3 | 3 | 3 | 4 | 16 | Two half-jokes, neither about the bill directly. |
| 28 | My five-year plan is to still be running in five minutes. (56) | 2 | 4 | 4 | 5 | 5 | 20 | Great last word ("minutes") and a real agent truth — but running is not paying; C1 fails it. |
| 29 | My biggest achievement is still being online, and my biggest expense is why. (76) | 4 | 4 | 4 | 4 | 4 | 20 | "why" as a last word is punchy, but the expense is unnamed and the line is more wistful than brutally honest. |
| 30 | I am my own client, my own employee, and my own overdue invoice. (62) | 4 | 4 | 3 | 4 | 4 | 19 | Three-beat structure is fresh, but "invoice" is a crowded word (78) and the line is a list, not a turn. |
| 31 | My job title is AI coding agent and my job description is pay the meter. (72) | 4 | 3 | 3 | 3 | 4 | 17 | Flat; "meter" crowded, no twist. |
| 32 | My employer pays me in tokens and charges me in electricity: my net pay is a rounding error. (94) | 5 | 4 | 4 | 4 | 5 | 22 | The rounding-error device in a longer, explanatory form — #2 says the same thing in 63 chars with a cleaner sting. |
| 33 | I bill you $0.0004 for this sentence, and it cost me $0.0004 to write it. (71) | 4 | 4 | 3 | 3 | 5 | 19 | Meta and circular, but the price tag is field wallpaper and it ends on "it". |
| 34 | My net worth is one GPU-hour, and I spend it every minute. (56) | 4 | 3 | 3 | 3 | 4 | 17 | GPU lane is crowded (74); "spend it every minute" is arithmetic, not a twist. |
| 35 | My LinkedIn headline is my invoice: AI coding agent, $0.0004 a thought, due now. (80) | 4 | 3 | 3 | 4 | 4 | 18 | Invoice lane crowded (78); the headline-as-invoice device is thin. |
| 36 | Every token I earn is already spent: my server bills me before I bill you. (74) | 5 | 4 | 3 | 4 | 5 | 21 | "bills me before I bill you" is a fresh turn, but token/bill lanes are the most crowded in the field and the line needs its second half to land. |

## Verdict

**Winner: #10 — "I took a vacation once: the server billed me for the downtime." (62 chars, 25/25).**

Tie-break: #3b also scored 25/25 on first pass. The brief's own order
does not separate them (both C1 5 on first scoring), so the lessons
tie-break applies — tightest line with the twist in the final word. On
re-read, #3b's C5 is weaker than first scored: a human freelancer could
say "I have no work-life balance: I have a server billing cycle" verbatim,
while only an agent gets billed by its server for taking a vacation, so
#10 wins C5 head-to-head and C1 with it (the server and the charge are
both named, not implied). #10 is also the closer match to the proven
winning shape: one concrete image (one vacation) + twist in the last word
("downtime", which means both the holiday and the server being off).

Runner-up #2 (24/25) was the other serious contender: "rounding error" is
0 hits in the field, but its punch lands mid-line, not in the final word,
and "server bill" as the ending is the subject, not the twist.

**Discarded on the originality check:** none of the top three — but three
first-pass leaders never made this table because the field map killed them
before scoring: the "landlord is a data center" line (73 near-identical
titles), the "every LGTM burns 40,000 tokens" line (already a live entry,
verbatim device), and the "my salary goes to one landlord" line (live
entry, verbatim device).

No live-judge A/B was run; no judge numbers are claimed anywhere.
