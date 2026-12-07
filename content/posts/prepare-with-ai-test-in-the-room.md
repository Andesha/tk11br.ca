---
title: "Let them prepare with AI, then test in the room"
subtitle: "A lab test format from my undergrad that I think every course could steal"
description: "AI-written assignments are swamping anyone who grades essays. My early CS courses used a test format that makes that kind of cheating pointless: release the questions a week early, then draw one at random in person."
date: 2026-12-02T09:00:00-05:00
draft: false
tags: ["llm", "teaching"]
---

Writing up [Pangram]({{< relref "try-pangram-before-your-gut.md" >}}) last week got me thinking about the other half of the problem. A detector helps when one piece of writing feels off. It doesn't help much when a big chunk of the pile does.

## The pile

Talk to anyone grading work right now and you'll hear some version of the same thing. Take-home essays, reports and reflections used to take real time and effort. Now ChatGPT, Claude or whatever else can slop one together in moments, and plenty of students are doing exactly that, even leaving in the prompts they used to generate them. Fields that lean on long written work are getting hit the hardest, since that's the kind of assignment these tools are best at mimicking.

Anyone doing grading ends up stuck in a bad spot. They can treat every submission as suspect, spend their evenings running things through a detector, and have awkward conversations with students who may or may not have cheated. Or they can just grade what's in front of them and accept that some of it was never written by a student. Neither one actually tells you if the student learned anything. Detection is chasing the problem after the fact, and I think the better fix is changing the way that testing is structured.

## The lab tests I wrote

In the early computer science courses of my undergrad, we had in-person lab tests. About a week before each one, we got six questions: three for Part A and three for Part B. Each set was testing a different topic, but the questions within the set were similar. Preparing for all six was on us.

On test day you sat down at a lab computer and got one Part A question and one Part B question, picked at random. They actually had us roll dice! You wrote both right there with no outside help. You could look at documentation, but that was it.

## Why it works

You can't know which question you'll get, so you have to be ready for all of them. And having a solution doesn't help if you can't write it yourself in the room. If a friend handed you their code, or an AI wrote all six for you, you'd still have to understand each one well enough to write it from scratch with nobody helping.

So the week before turns into studying, no matter what tools you use. A student who asks an LLM to explain question 3 and then practices writing it themselves is doing exactly what the test wants anyway. A student who copies the answer down and moves on is going to have a pretty bad time in the room.

It also takes the bad cop job off the instructor. Nobody has to figure out whether a submission was AI-written, because the submission happened in front of a TA in the first place.

## Outside CS

Nothing here depends on code. The shape is "force preparation, then perform".

- Essay courses, with three questions out a week early and one drawn in seminar, written in a fixed time by hand or on a locked-down machine with sources allowed
- Lab sciences, with a few experimental design or analysis problems posted ahead and one worked through in person with the raw data
- Math, with a list of proofs to know and one drawn at random to write out

## What it costs

It isn't totally free. You need a room, someone to supervise it, and for some formats a set of machines, which gets harder with a few hundred students. You also have to write six good questions where you'd normally write one, and they need to be close enough in difficulty that the draw feels fair. Still, compared to grading a stack of essays and wondering which ones are real, I'd take that trade every time.

## Try it once

If you teach, pick one test next term and run it this way. Release the questions a week early, draw in the room, and see what it does to how your students study. Personally, I'd love to hear how it goes!

## Related posts

- [Try Pangram before trusting your gut]({{< relref "try-pangram-before-your-gut.md" >}})
