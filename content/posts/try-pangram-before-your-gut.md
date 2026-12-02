---
title: "Try Pangram before trusting your gut"
subtitle: "The AI detector researchers should know about, for now"
description: "Most AI detectors earned their bad reputation. Pangram's published false-positive rate is around 1 in 10,000, so if a piece of writing worries you, run it there before trusting your gut."
date: 2026-11-30T09:00:00-05:00
draft: false
tags: ["llm"]
---

Sean Goedecke wrote a post last week asking [who gets to decide if something is written by AI](https://www.seangoedecke.com/who-gets-to-decide-if-something-is-written-by-ai/). His take is that the fight over AI detectors is really about power dynamics, and that if you take the tools away, what's left is communities that aren't experts deciding things on gut feel. He thinks that's worse, and his arguments are interesting, but they're not really why I'm writing this.

For me it's about something smaller he drops: [Pangram](https://www.pangram.com) is currently the best AI detection tool out there. If you run a lab, you've probably heard that "AI detectors don't work," and for a lot of tools that's certainly the case. Pangram is different enough that if you're seriously worried about a specific piece of writing from a colleague or otherwise, you should run it through Pangram before you speak up.

## The false positive numbers

Jessica Hullman went through the published audits in [a post on the Columbia stats blog](https://statmodeling.stat.columbia.edu/2026/11/17/the-2026-pangram-social-justice-misinformation-wars-collective-understanding-of-binary-classification-takes-a-hit/) a couple of weeks ago. Her short version is that on texts of reasonable length, about 50 words and up, false positives are extremely unlikely.

The biggest numbers come from Pangram's own model card for version 4.1, released in October:

- 70 false positives out of 781,981 English web documents, about 1 in 11,000
- 33 out of 1,000,000 documents across 104 languages
- 0 out of 15,420 documents by English-as-a-second-language undergrad and grad students

That's with a pretty brutally strict definition, too. If any segment of a human-written document gets flagged as AI, the whole document counts as a false positive. Yes, these are mostly the company's own numbers, so be a bit skeptical. The smaller independent audits line up though. Epoch AI found zero false positives on 495 human passages, and Karr and colleagues found zero on 306 abstracts from 2013 to 2015.

The ESL number is the one I'd point to if you have international students. A lot of the "detectors are biased against non-native speakers" reputation goes back to a 2023 Stanford study of 91 TOEFL essays, which didn't test Pangram at all. Pangram 4 was later audited on that same essay set and flagged none of them.

## What a flag means

A flag is a piece of evidence, not a full verdict. Pangram is deliberately tuned to avoid false positives, and the cost is that it misses more AI text. Its false negative rate is about 40 times its false positive rate. So a clean result doesn't prove a person wrote something, but a flag on a long document is a pretty strong signal.

A few things to know before you act on one:

- Short text is less reliable, so I wouldn't lean on it under about 50 words
- Asking the model to imitate a specific author's style gets past it more often. Epoch AI saw it miss 10% of those
- It detects who wrote the words, not who had the ideas

That last one matters most for a PI. If a student had an LLM "fix the grammar" across a whole draft, Pangram will flag it, and it's doing exactly what it was built to do. That's a conversation with the student about how they wrote it, not a misconduct report.

## For now

Pangram is the best one right now, and that could easily change. So bookmark it, use it when something actually feels off, and check back on the audits in a year. Personally, I'd much rather have a tool with published error rates than a reviewer squinting at em dashes.

## Related posts

- [Let them prepare with AI, then test in the room]({{< relref "prepare-with-ai-test-in-the-room.md" >}})
