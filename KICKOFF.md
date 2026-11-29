# Kickoff: start a new topic

About 15 minutes before step 1.

## 1. Make the repo

1. On GitHub, open this template repo and click **Use this template** -> **Create a new
   repository**.
2. Name it `<topic>-lab` (e.g. `chat-lab`, `url-shortener-lab`, `rate-limiter-lab`).
3. Clone it:

```bash
git clone https://github.com/<you>/<topic>-lab.git
```

```bash
cd <topic>-lab
```

4. Check the empty app runs (see "Run the empty app" in `README.md`).

## 2. Paste this to Claude (Claude Code, in the new repo)

Fill in the two `<...>` and send it:

```
New system design lab from the template. Topic: <topic, e.g. "Design WhatsApp">.
Source design: <link to the Hello Interview breakdown, or "none">.

Follow CLAUDE.md. Do only kickoff + step 1 (paper, no code):
1. Replace every TODO(topic) in CLAUDE.md, README.md and docs/ for this topic.
2. Write docs/design/01-04 from the source, in our own words, plain ASCII.
3. Name the invariant: the one hard property this system must never break.
4. Propose the step plan (paper, naive, break it, fix 2-3 ways, deep dives) in
   docs/design/00-approach.md and the README step table.
5. Write docs/steps/step-01-the-problem.md with 3 multiple-choice questions.
6. Rename "lab" to the topic in render.yaml, infra/aws/variables.tf and compose.yaml only
   if I ask; the default names work as they are.
Open a PR on branch step-01-the-problem. Do not start step 2.
```

## 3. Things to decide in step 1 (Claude will ask or propose)

| Question | Ticketmaster example |
| --- | --- |
| What is the one hard property (the invariant)? | A ticket is sold at most once |
| What does "break it" look like under load? | 200 buyers, 20 seats -> 28-42 sold |
| Which 2-3 fixes will we compare? | Row lock vs optimistic version vs conditional update |
| Which non-functional requirements become deep dives? | Holds, flash-sale queue, cache, search |
| What is below the line (not built)? | Payments, admin, booking history |

## 4. Topic ideas, with their invariant

| Topic | Invariant | "Break it" step |
| --- | --- | --- |
| URL shortener | short codes never collide; redirects stay fast | 2 writers create the same code |
| Rate limiter | never more than N requests per user per window | a burst against a naive counter |
| WhatsApp / chat | no message lost; order kept per chat | reconnect mid-send |
| News feed | a new post reaches followers fast | fan-out for one celebrity |
| Dropbox | two editors never silently overwrite each other | concurrent upload of one file |
| Uber | one driver never gets two riders | 2 matches race for 1 driver |

## 5. Keep the template better

Learned something in a topic that every lab needs (a fix, a script, a rule)? Add it to this
template repo too, in a small PR.
