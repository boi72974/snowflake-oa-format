# Snowflake Online Assessment: How Many Questions, How Long, What Gets Tested — and How to Prepare Without Wasting Two Weeks (Format by Role, Scoring Rules, and the Mistakes That Cost Points)

Most candidates who receive a Snowflake online assessment report the same shape: HackerRank, three coding problems, 90 to 120 minutes, difficulty in the medium-to-hard range. The invitation email is the only source of truth for your specific test — Snowflake's own careers "Get hired" page describes a 30-minute recruiter screen, 60-minute technical interviews, and a panel of three to five rounds, but never mentions an online assessment at all. Everything else about the OA comes from candidate reports, and those reports cluster heavily around intern and new-grad pipelines.

This guide covers the reported format, how it changes by role, the question types that keep showing up, how hidden test cases and proctoring actually work, and the practical lessons from a 2024 candidate's OA that cost points even after all sample cases passed.

## First, make sure you're preparing for the right test

Searching "snowflake online assessment" pulls up two products with confusingly similar names: Adaface's "Snowflake Online Assessment Test" and Mercer | Mettl's "Snowflake Test." Both are employer-side screening tools that test knowledge of the Snowflake *data platform* — virtual warehouses, data sharing, performance tuning, SnowSQL, access controls. Adaface even describes a ~55% pass threshold for recruiters to filter candidates. If you're a job seeker preparing for Snowflake the company's hiring OA, practicing virtual warehouse multiple-choice questions will take you nowhere. The company's OA is a general coding test, not a platform-certification quiz.

One more boundary worth knowing: AI interview-assistant products on the market position themselves for use *before* the assessment, in mock-interview practice. During the OA itself, no assistant, search, or second person is allowed unless your invitation says so in writing — more on that in the proctoring section.

## Quick take if you're short on time

If your OA is already scheduled and you need pattern-focused coding prep rather than starting from a 4,000-problem LeetCode pile, AlgoMonster organizes its content around repeatable patterns (heaps, two heaps, sliding window, DP, topological sort, binary search on answer), which lines up well with the question types candidates report for Snowflake. The Pro plan was listed at $99/year and the lifetime plan at $189 (one-time, against a $378 list price) on the official subscribe page as of October 2026 — pricing at this vendor moves around, so confirm the live figure. 👉 [check AlgoMonster's current plans and pricing](https://algo.monster?fpr=li69)

## Format at a glance

| Element | What candidates commonly report |
| --- | --- |
| Platform | HackerRank, with a built-in editor and auto-grading |
| Questions | Three coding problems in most reports |
| Time limit | 90 minutes in several reports, two hours in others; prep guides cite 75–120 minutes |
| Difficulty | Medium to hard; one report described all three problems as dynamic programming |
| Personality / logic sections | None reported |
| Who gets it | Mostly intern and new-grad candidates, soon after recruiter contact |
| Official confirmation | None — Snowflake's careers page omits the OA entirely |

Treat the invitation as final. A 2024 new-grad candidate reported 90 minutes, three problems, no personality or logic sections, sample test results visible and grading cases hidden. A 2026 senior software engineer report described a different format: two problems in a 90-minute window, both visible from the start and swappable, auto-graded on HackerRank. The senior variant is a single report, so don't count on it — but don't be shocked if your test has two questions instead of three.

## Format changes by role

| Role | What to expect |
| --- | --- |
| Intern / new grad | OA arrives quickly after recruiter contact; for many internships it is the primary technical screen |
| Backend / platform / services SWE | Standard DSA test, 2–3 problems, occasionally string parsing or concurrency-safe patterns |
| Query processing / database internals / compiler | Algorithmic questions plus mathier or graph-flavored problems, often nudging toward heaps or DP |
| Data engineering / analytics engineering | General coding plus a SQL section: joins, window functions, deduplication, top-k per group |
| SRE / infrastructure | Log parsing, rate limiting, concurrency edge cases, sometimes troubleshooting-style challenges |
| Senior | Some candidates skip a generic OA and go straight to live rounds; many still complete one as an initial filter |

## AlgoMonster plans and what they actually include

| Plan | Included content | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free | Pattern flowchart, limited AI assistant usage, community support; templates, lessons, and company question banks locked | $0 | — | [start with the free tier](https://algo.monster?fpr=li69) |
| Pro | Core Patterns, Company Question Banks, AI Coding Interviews, Low-Level Design, Foundation, LLM Fundamentals, Agentic Workflows, plus free content updates | $99/year (shown as roughly $8.25/month) | Annual | [view the Pro plan](https://algo.monster?fpr=li69) |
| Lifetime | Same Pro content and updates as a one-time purchase; earlier promotions also advertised a coaching session — verify current benefits before paying | $189 one-time, against a $378 list price | One-time | [compare annual vs lifetime pricing](https://algo.monster?fpr=li69) |

Two honest limits before you buy. First, independent reviews have quoted noticeably different prices (some as high as $149/year or $459 for lifetime), which tells you pricing here shifts often enough that you should confirm the live figure on AlgoMonster's own site rather than trusting any single review. Second, AlgoMonster is a data structures and algorithms product. It has no SQL course and no system design track (low-level design is an add-on; architecture discussions are not covered). If you're applying for a data engineering role, you'll need separate SQL practice regardless of which plan you pick, and specialized courses like Quant SWE prep are sold separately.

## Question types that keep showing up

Candidate reports and prep guides converge on a fairly consistent pool. The coding side maps to these LeetCode-style patterns:

1. Merge K Sorted Lists — heap / divide and conquer
2. Find Median from Data Stream — two heaps / streaming
3. Top K Frequent Elements — hashing / heap
4. Sliding Window Maximum — monotonic deque
5. LRU Cache — hash map + doubly linked list
6. Course Schedule — topological sort / cycle detection
7. Critical Connections in a Network — bridges (Tarjan)
8. Decode String — stack / string parsing
9. Koko Eating Bananas — binary search on answer
10. Kth Largest Element in a Stream — heap / streaming

Recent intern reports add a string-pattern problem, a bit-string counting or union problem, and a task-scheduling problem. Thematic guides highlight dynamic programming as especially frequent — Coin Change, Longest Increasing Subsequence, Decode Ways, Partition Equal Subset Sum — with at least one candidate reporting all three problems as DP. Bit manipulation (Counting Bits, Single Number), heap-based scheduling (Task Scheduler, Meeting Rooms II, Single-Threaded CPU), and graphs (Course Schedule, Network Delay Time) round out the list.

There's a reason the pool looks the way it does. Snowflake's problems tend to reflect data-at-scale conditions: streaming and incremental processing, memory-aware structures, top-k-per-group and deduplication patterns, JSON parsing, and multi-tenant efficiency traps that punish quadratic solutions. Code clarity, naming, and complexity all count, and interviewers may review your OA solutions when deciding what to ask in live rounds.

## SQL for data roles

If your role includes a SQL section, four patterns come up repeatedly in prep guides: Department Top Three Salaries (window functions), Nth Highest Salary (subqueries), Consecutive Numbers (windows or self-join), and Trips and Users (joins plus aggregation). A representative top-k-per-group question asks for the top 3 events by score per user, with ties resolved deterministically:

sql
SELECT * FROM (
  SELECT e.*,
         ROW_NUMBER() OVER (
           PARTITION BY user_id
           ORDER BY score DESC, event_time DESC
         ) AS rn
  FROM events e
) t
WHERE rn <= 3;


The graded details are partition semantics, deterministic tie-breaking columns, and avoiding N+1 subqueries. A related deduplication pattern keeps only the latest event per (user_id, event_type) using ROW_NUMBER() with a secondary sort key like id. Practice nulls, duplicates, and ordering — live rounds for data roles walk through exactly those edge cases.

## What the scoring and proctoring actually do

HackerRank grades each question against hidden plus sample test cases, so partial credit is real: a brute-force solution that passes the small cases earns points even on a hard problem. Snowflake publishes no cutoff. With three medium-to-hard problems in 90 to 120 minutes, a realistic target is two complete solutions and genuine progress on the third.

Proctoring runs through HackerRank's Proctor Mode. It flags exits from fullscreen, tab switches, and leaving the test window, then generates an integrity report afterwards that includes copy-paste content — what you pasted shows up in the log. You accept an honor code before the timer starts, and the rules on the invitation's first page are the ones that apply. Unless the invitation permits it in writing: no AI tools, no searching for solutions, no second person. The enforcement matters less than the reason — Snowflake's live interviewers will ask you to explain your approach, and may ask you to extend or optimize your own OA solution, so only your actual understanding carries you past the test.

## A 2024 OA, problem by problem

A final-year CS student who took the OA in fall 2024 (90 minutes, three problems, applied through a university portal, OA arrived about ten days later with a seven-day completion window) left a detailed write-up that's useful precisely because the platform itself wasn't the hard part:

- **Problem 1 — Longest Consecutive Sequence.** The prompt explicitly required O(n). A hash-set approach passed; a sort-based O(n log n) solution failed the largest hidden case. The author called this the single most common way to lose points on a Snowflake OA.
- **Problem 2 — Group Anagrams.** Using a 26-element character-count tuple as the dictionary key runs in O(n·k) versus O(n·k log k) for the sort-as-key version. The input sizes probably don't make the difference visible, but the grading rubric rewards noticing it — the author called the optimization out in a comment.
- **Problem 3 — in-place matrix rotation.** Transpose plus row-reverse composes into a 90-degree clockwise rotation in O(n²) time and O(1) space. The input parsing was strict about whitespace, and the author's first submission died on a parse error.

The candidate had prepared trees and topological sort; neither appeared. The recommendation was still to prepare them, because the pool rotates and tree or graph problems show up in at least half of reported Snowflake OAs. On timing, the advice is concrete: budget 30-30-30 on a three-problem 90-minute test. Don't overspend on problem one just because it's comfortable — the third problem is where most candidates run out of time, and it's where the constraint-heavy hidden tests live. And pad the edge-case coverage yourself: empty inputs, single elements, duplicates, and whitespace-heavy strings are exactly what sample cases leave out. One failed problem in this OA can close the door.

## A two-week prep plan

Reported difficulty runs higher than most new-grad tests, so two weeks is a sensible window rather than a cram weekend. A structure that matches the reported pool:

1. **Days 1–3:** Arrays, strings, hash maps, sorting — three mediums a day.
2. **Days 4–7:** Dynamic programming. Write the recurrence in a comment before writing code, then memoize.
3. **Days 8–9:** Bit manipulation and heap-based scheduling problems.
4. **Day 10:** Graphs — topological sort, BFS, Dijkstra.
5. **Days 11–13:** Full simulations. Three unseen problems (one medium, two hard) in 90 minutes, no notes; repeat once at the 120-minute mark if your invitation allows two hours.
6. **Day 14:** Light review. Re-solve the three problems you found hardest and check your setup.

If you learn better from templates than from ad-hoc problem grinding, this is where AlgoMonster's structure pays off: its pattern flowchart and template lessons map directly onto the heap, two-heaps, sliding window, DP, topological sort, and binary-search-on-answer types above, and the company question banks are organized per employer. User reviews describe using it as a textbook and then drilling matching problems on LeetCode, which is roughly the workflow the simulation days require. The free flowchart is worth a look even if you never pay — the paid tiers unlock the templates and company-specific material. 👉 [see AlgoMonster's Pro plan and pattern catalog](https://algo.monster?fpr=li69)

## After you submit

A pass typically leads to recruiter feedback within a few days about next-round timing. From there, Snowflake publishes the rest: a 30-minute initial screen with a recruiter and/or hiring manager, 60-minute technical interviews covering coding and/or system design, then a panel of three to five 60-minute interviews, possibly including a 30-minute tech talk depending on level and role. The team debriefs after the final round and usually decides within a few days. The whole process runs two to four weeks. Expect live coding with interviewers, at least one round possibly in person, and note that silence 30 days after applying generally means your qualifications didn't match. System design directions candidates report include ingestion pipelines that handle late and duplicate events, resource-aware job schedulers with concurrency caps and fairness, and rolling-window metric aggregation — graded on scale, correctness, failure modes, and cost.

## FAQ

**How many questions are on the Snowflake OA?** Three in most reports. One 2026 senior-engineer report described two. Your invitation is the definitive answer.

**How long is it?** Most reports say 90 minutes; some say two hours. Prep guides put the range at 75–120 minutes. Plan your time budget around what the invitation states.

**Can I use AI tools during the test?** No, unless the invitation explicitly allows it. Proctor Mode logs tab switches and pasted content, and live interviewers will test whether the solution is really yours.

**Do data roles get SQL questions in the OA?** Often yes, per prep guides: a SQL section covering joins, window functions, deduplication, and top-k per group alongside general coding.

**Does Snowflake officially acknowledge the OA?** No. The careers page describes screens and interviews only. Every OA detail in circulation comes from candidate reports, which is why formats vary by team, level, and year.

## Which plan makes sense, and what to check before you pay

If you're an intern or new-grad candidate staring at a Snowflake invitation, pattern-based DSA prep is the highest-leverage spend, and the annual Pro plan at $99 covers a full recruiting season plus simulation practice. If you expect to interview again over multiple years, the lifetime plan at $189 beats two years of annual renewals ($198) while removing the renewal question entirely. Data engineering and analytics candidates should treat any plan as the coding half only and budget separate time for SQL windows and joins. Senior candidates face a different picture: some skip the OA, and the live rounds lean on system design, which AlgoMonster doesn't cover — pair it with a dedicated architecture resource or skip it.

Before paying, do two things: confirm the current price on the official page (this vendor's pricing moves), and check whether your invitation has arrived yet, since the seven-day completion windows candidates report don't leave much slack for starting prep from zero. 👉 [check AlgoMonster's current pricing before your window opens](https://algo.monster?fpr=li69)
