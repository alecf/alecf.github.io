---
title: What I hand to the AI, and what I keep
description: How I actually build side projects with an AI agent, what I'm sure of, and what I'm not.
---

{% comment %}
  DRAFT. Claude wrote this from the project READMEs. Rewrite it in your own words
  before it goes out, and fix or delete every [GUESS]. To publish, move it to
  _posts/YYYY-MM-DD-what-i-hand-to-the-ai.md.
  This note is a Liquid comment, so it never reaches the page or the feed.
{% endcomment %}

I've been writing software for more than thirty years, starting on the original Netscape Navigator. For the past while [GUESS: how long?], most of the code in my side projects has been written by an AI agent, mostly Claude Code. That sentence makes some people I respect wince, and I understand why. So here's what it actually looks like: the parts I'm sure of, and the parts I'm not.

## What I hand over

Typing, mostly, and a lot of the reading. If I know what a function should do, the agent writes it and its tests faster than I would. If I need to know how macOS reports compressed memory, or what changed between two Zig releases, it digs through docs and headers far more patiently than I do at 11pm.

That's what made [Dr. Creep's Castle](/#dr-creep) possible. I took the 1984 Commodore 64 disk and started working it from disk image to 6502 assembly to Zig, a language I didn't know. Without an agent it would have stayed a someday project. With one, the game boots on a from-scratch 6502 interpreter, and I'm swapping the original routines for native Zig one at a time. I wrote a [tutorial](/dr-creep-in-zig/tutorial/) as I went, because explaining each step was how I made sure I understood it and hadn't just watched it scroll by.

## What I keep

The decisions about what the thing is for. [Total Recall](/#total-recall), my Mac memory app, lives by one rule: blue is RAM, amber is not. Nothing else in the app gets a color. It's always easy to add one more color, one more option, one more panel. Saying no to that is the product, and it's my job.

I also keep deciding what's worth doing. [Thicket](/#thicket) is a small CLI that reports duplicated code and tangled modules in a TypeScript codebase. I built it to be read by an LLM inside a refactoring loop, but it deliberately judges nothing: no score, no grade, no pass or fail. It lists candidates with exact locations, and something with judgment decides what to fix: the model first, then me. That's how I want to work in general. Let the machine do the counting, and keep the deciding with someone who answers for it.

And I keep the guardrails. Most of my repos have a `CLAUDE.md` or `AGENTS.md` that works as the project's memory: build commands, conventions, and the mistakes I don't want to pay for twice. The Dr. Creep one has a section titled "Zig 0.16 gotchas (cost real time; don't rediscover)." [GUESS: I write and prune these myself, and I read every diff before it merges.]

## Don't trust it, check it

The biggest thing I've learned is that "the model knows" is the wrong way to think about it. [hey, man!](/#heyman) turns a plain-English request into a shell command, but before it answers, it reads the man pages actually installed on your machine. Ask it for a `stat` command on a Mac and you get BSD flags. On Linux you get GNU ones. It also has an eval suite: requests with known-good answers, graded automatically and run across models, including small ones that run locally. That's how I find out whether a cheaper or local model is good enough, instead of guessing.

## The real concerns

I don't think the worries about this are overblown, so I don't want to wave them away.

**Labor.** These models were trained on an enormous amount of other people's work, including open source written by people like me, mostly without asking. And the same tools that let me finish a weekend project are being sold to companies as a reason to hire fewer people. I don't have a fix for that. I think the answer is collective, not individuals abstaining [GUESS: keep or cut], and I'd rather know these tools well and talk about them plainly than pretend they aren't changing the job.

**Energy.** Big models cost real power and water. Where I can, I push work to small or on-device models. [Photo Restore](/#photo-restore) runs entirely on your Mac with Core ML, with no cloud and no accounts, and hey, man! works with local models. That doesn't cancel out what I use while building, and I won't pretend it does.

**Slop.** It's now trivial to generate an app that looks finished and isn't. My answer is boring. Projects on my site are labeled Live, Early or In progress, and I try to mean it. They have tests, and where it matters, evals. If something is half-done, I'd rather say so on the card than have you find out.

## What I'm unsure about

Whether I'm learning as deeply as I used to. I can read Zig now, but I'm not sure I could write it as well on my own as I could have if I'd ground through it alone. [GUESS: is this how you feel?]

What this means for open source. I'd love contributions to these projects, and I don't yet know what it means to invite people into a codebase an agent wrote most of, or how to credit that honestly. For now, many of my commits carry a "Co-Authored-By: Claude" line, because it's true.

I'll keep writing here about what I build and how. If you work the same way, or think I've got something wrong, I'd like to hear it. [Add your Bluesky handle or email.]
