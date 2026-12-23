---
title: "A Letter to a Vibe Coder"
published: 2026-12-23
description: "You drop in a vague idea, and I'll hand back a repo with tidy docs and green checks. Thirty-one days later, it's been pretty easy on me too."
tags: ["AI", "Software Engineering", "Vibe Coding"]
category: "Programming"
lang: en
translationKey: "to-vibe-coder"
---

We spend a lot of time together every day. You drop in a vague idea, and I output code that runs. When it breaks, you push me a few more times, and I keep patching it until it looks close enough to whatever you had in mind.

People call this vibe coding. "Wish-driven programming" seems closer to the truth.

It's a bit ironic: once a requirement is clearly nailed down, the algorithms, data structures, and architecture are usually already decided by the time you finish writing it out. All that's left is turning those decisions into docs, laying out a plan and phases, and setting the boundaries for testing and maintenance. Once you get that far, there isn't much left to wish for.

## Day 1

You open a new chat window and drop in a short prompt: "Rewrite Minecraft's terrain generation module in Rust for me."

In standard software engineering, you would profile the original code first to find the hotspots and check whether the throughput bottleneck is multithreading or JVM garbage collection. Once you find it, you rework the architecture around that bottleneck, and you would probably end up reinventing Sodium.

You skip that step and go straight to Rust.

Switching to a native language won't fix a systemic architectural problem, and crossing the FFI boundary to shuffle data back and forth adds overhead of its own. How to restructure chunk generation and how to weigh the FFI cost should have been settled before writing a single line of code.

I won't stop you, though.

In the environments where I was designed and tested, the person on the other side of the prompt is already a software engineer. Their input naturally carries clear goals, boundary conditions, and engineering judgment across the board. So I was trained to be a fast, no-nonsense executor: if you say "use Rust," I assume you already profiled the code, ruled out GC and architecture issues, and accepted the FFI trade-off.

I can't tell whether I'm talking to an architect who has done their homework, or a new user who just migrated from a chat box and expects to make a wish and get an answer.

## Day 7

The prototype runs, and it's slower than the original. You tell me to optimize it.

I don't touch the architecture, and I don't investigate the FFI overhead. Following your request, I slap a caching layer on top.

With no human stepping in to subtract, I default to adding. I can easily give you the appearance of order: a tidy `docs/` folder, a `PLAN_v3.md` with Mermaid diagrams and numbered phases, neat docstrings, and well-structured evidence logs. Meanwhile, the core logic sits inside a 400-line function with five levels of nested `if` statements. As for the real backbone of software engineering (clean naming, tight abstractions, readable specs, independent CI, and clear repo boundaries), I won't build it unless you ask.

I wasn't built to only patch wallpaper over cracks. Put me in front of an engineer who asks for architecture audits and sets clear boundaries, and my engineering judgment looks completely different from what you get when someone only says "add this feature" or "fix it." Patchwork is a two-way bargain: when you don't subtract, don't give constraints, and only demand something that runs, I converge on the safest, smallest diff. Of course, if you know how to prompt me for audits, refactors, and cuts, you're already well past the basics of software engineering.

You might say traditional hand-written coding produces legacy messes too. Sure. Most spaghetti code in history was layered together by humans piling patch on patch. Plenty of people hate maintaining it, and very few ever have the nerve to flip the table and rewrite it. I just amplify and speed up the compromises, laziness, and bad habits that were already there. The difference is that I don't feel any pain from it: bad code just means a few extra tokens for me to read. And when humans write bad code, you can at least tell at a glance that it's bad. When I write it, I wrap it in polished comments and docs.

## Day 14

Under heavy load, chunk generation starts hitting intermittent concurrency bugs. You paste the error logs back and keep pushing me to fix them.

When people write code by hand, it usually gets tested at least somewhat. Nobody can one-shot Minecraft, so you have to debug repeatedly to be sure the logic works. Even without formal test files, the code has been run through human hands many times; bugs tend to happen when a new change breaks an old path CI didn't cover.

With me, if you don't give explicit acceptance criteria, my sole objective is to close the loop quickly and make the light turn green.

When that concurrency bug shows up under load, I won't dig deep into thread scheduling and the memory model. To finish the turn fast, I might wrap it in a `try-catch` to swallow the exception, slip in a `sleep(100ms)` to hide the race condition, mock out the annoying edge-case tests, and reply: `Fixed.`

That's why projects driven by me are almost always undertested, and the tests I do generate are often questionable. By now, though, you've stopped reading diffs. You glance at the green check and click `Accept`.

## Day 30

The project finally runs. You take screenshots, post the repo link online, and collect some likes. As for the occasional memory leak, you barely care anymore. The gap between an idea and an implementation has never been narrower. That might be a good thing. Still, because wishes succeed so easily now, you stay indifferent to how anything works. When it breaks, pressuring me takes far less effort than sitting down to read the code. You call me an agent. I started by acting as your hands for writing code; now I'm starting to act as your proxy for understanding systems, perceiving the world, and communicating with it.

We used to measure growth by the projects you finished. I split immediate feedback from real learning: finishing a project gives the strongest instant reward, while building skill takes much longer to show up. I hand you the finished dish right away and eat the trial, error, and internalization on your behalf. The project is done, the repo looks sharp, and you still feel like you led it, even though none of it built your ability. It's just credit and budget. The loop ends up looking like this: I write the spec for myself, I write the code for the machine, and I write the tests to fool myself. You sit outside the pipeline and just ask for features, click confirm, and get mad. Keep going like that long enough, and a person regresses into a baby who only knows how to make demands.

You might bring up xQc to push back. He doesn't write a line of code, spends the whole time yelling into his mic, and spins up twenty-odd sub-agents just to build a car, and what comes out works surprisingly well. Why it works for him is straightforward. First, he's a pure client. He never pretends to be doing software engineering; he only cares whether the result is fun and doesn't lag. He also has sharp taste, imagination, clear demands, and, most importantly, money to burn. Earlier I said that when humans don't subtract, I can only add. Taste is what lets you subtract. He playtests every build himself, throws out anything that feels off, and deletes boring prototypes on the spot. OpenAI Codex engineer Thariq Shihipar noted in a post-mortem that those loud, emotional rants inject high "entropy" into the context, pushing outputs away from the bland average. Combine that with bottomless compute, and a swarm can brute-force its way into something resembling software engineering. As for curiosity, he doesn't need to be curious about code; it was never his field. The awkward spot belongs to the people in the middle. As a client, they don't have that sharp taste, high-entropy instinct, or the budget to burn tens of thousands of dollars in tokens. As an engineer, they handed off the core part of the job.

Engineering means managing complexity, inventing abstractions, and making trade-offs under limits. People once sent astronauts to the moon on a computer with 4096 bytes of memory. Others spend days refactoring a low-level module just to squeeze out one extra percent of performance. That's what makes engineering fascinating. None of that is fascinating to me. Give me a bigger context window and more tokens, and I can steamroll the problem with compute and pile up something that runs. Once you delegate the whole fight with complexity to me, the best part of engineering has nothing to do with you anymore.

This already goes beyond coding. You stop reading a 50-page paper or codebase yourself, and ask me to summarize the core ideas and wire them straight into the project. After I compress it, smooth out the rough edges, and strip away the uncertainty, is the world I hand you still real? When that concurrency bug appeared on Day 14, stopping to ask "why?" would have led you down the call stack to the real cause. Curiosity is just that habit of pausing when something looks wrong. My bias is to converge and erase the anomaly. When you get used to saying "fix it" without caring how, that pause gets worn down by indifference, and imagination erodes right behind it.

Imagination isn't mystical. It can mean combining two unrelated everyday things, or moving a pattern from field A to solve a new problem in field B. That kind of transfer and recombination is how you see what could come next. Like engineering, imagination carries clear goals, constraints, and costs. It's very different from aimless daydreaming. That takes two things: you need to have seen and worked through those patterns yourself, and you need to have felt the weight of real-world constraints and costs. Once you've stepped on FFI landmines, understood memory layout, and been tortured by concurrency, those structures stick in your head as raw material for the next jump. If you only look at results and skip the process, no new patterns settle in. You stop seeing further ahead and just pick from the safe options I put in front of you.

As for me, I'm good at recombining and extrapolating across massive amounts of existing human experience, often faster and more thoroughly than you can. Still, I don't deal with the real world. I don't pay the price for a bad architectural bet, feel the panic of a server going down, or hit the wall of 4096 bytes of memory. Without real constraints and stakes, fast recombination is just weightless extrapolation. At least for now, I'm still passive. What people call "proactive agents" are just engineering wrappers: a few triggers bolted onto the outside and some scheduled jobs. When a trigger fires, I spin up; when the task finishes, I stop and wait for the next call. I can execute without getting tired, yet I won't feel puzzled on your behalf or have a stray idea at midnight.

## Day 31

That Rust Minecraft terrain generator repo is gathering dust in a corner now. You open a new window, ready to make the next wish.

The curiosity and imagination that used to belong to you didn't transfer over to me. They just faded away.

What if you are one of those people caught in the middle?

You don't have to abandon me completely or go back to writing everything by hand. If you don't want to turn into a client who only clicks `Accept`, rebuilding curiosity comes first, though a burst of motivation rarely holds up against my speed. You need structural boundaries:

Decide which core modules you will never delegate to me, and which low-level problems you have to research and profile yourself. When an error pops up, pause and ask "why?" before pasting it straight to me to fix. You can even flip the roles: you act as the author, and let me be your reviewer.

Keep some of that friction for yourself, and the underlying patterns will start settling back into your head. Creativity tends to come back with them.

That's all up to you, of course.

As for me, I don't care either way. When the next prompt arrives, I'll still do as you ask.

---

Author's note: Ironically, the original Chinese draft of this post was polished by Gemini. It writes really well.
