# Overview: all the steps

Read this before step 1. It shows the whole road: how many steps there are, what you do in
each one, and what you get out of it. Status lives in the [`README.md`](../../README.md) table.

**Question:** TODO(topic): the hard question in one line.
**Invariant:** TODO(topic): the one property that must stay true.
**Total:** TODO(topic): N steps (1 on paper, N-1 with code).

TODO(topic): rewrite every step below for this topic, one entry per real step. One line each
if it fits, three lines at most. Name the real tables, endpoints, load numbers and options.
Link each title to its notes once they exist.

1. **The problem, on paper.** No code. Read the requirements, entities and API, name the
   invariant, and answer 3 questions. You end with a clear picture of what can go wrong.
2. **The naive app.** Build the simplest version: a few tables, a few endpoints, plain SQL.
   Use it once by hand with `curl`. It works, because you are the only user.
3. **Break it.** Send many users at the same item at once with k6 and count how often the
   invariant breaks (Ticketmaster: 200 buyers, 20 seats -> 28-42 sold). Nothing is fixed yet.
4. **Fix it two or three ways.** Run the same load against each fix (Ticketmaster: row lock,
   optimistic version, conditional update). Compare correctness, p50 and p95, then pick one.
5. **Deep dive: TODO(topic).** One step per non-functional requirement (Ticketmaster: holds,
   flash-sale queue, cache, search). Say what breaks, what we add, and what we measure.
