---
title: "A Canadian model doesn't mean your data stays in Canada"
subtitle: "Where a model comes from and where your prompts go are two different questions"
description: "\"Canadian AI\" can describe where a model was made or where your data is processed. If you're responsible for the data, only the second one matters, and you have to check it yourself."
date: 2026-12-07T10:00:00-05:00
draft: false
tags: ["agents", "workflow"]
---

I run [Brine](https://docs.alliancecan.ca/wiki/Nibi#Brine:_AI-as-a-Service_platform), the AI-as-a-Service platform on Nibi. The most popular model it serves is Qwen, which comes from Alibaba in China. Every prompt sent to it gets processed on hardware in Canada.

If you flip it around, it presents an interesting discussion. Picture a model built by a Canadian company that you reach through an API hosted somewhere else. The model is Canadian, but your prompts could be leaving the country. The model's passport pretty much tells you nothing about where your prompts go at all.

## "Canadian AI" is two claims

When something gets sold as "Canadian AI," it can mean the model was made by a Canadian company. It can also mean your data is processed in Canada. Those aren't the same claim, and the label usually doesn't say which one you're getting, much like eggs in the grocery store.

If it's up to you to keep your data secure, the second one is what matters. Where the model was trained and what it was trained on are worth thinking about, but that's a different post for a different time. For your data, the question is where the request goes and what happens to it once it gets there.

A lot of people may think that something is Canadian, but if you don't know the data centre, you don't know anything else about it. You have to be careful. Even processing in Canada isn't the whole story. Brine's own terms still say not to send it sensitive data, so where the hardware sits is really only one of the questions.

## Ask before you send anything

Before you put research data into a service sold as Canadian, ask:

1. Where does inference physically run, and who operates the data centre?
2. Does the request pass through another provider or API outside Canada, even if the company is Canadian?
3. Are prompts and outputs logged or retained, for how long, and can they be used for training?
4. Who could be compelled to hand that data over?

If nobody can answer these, treat the service as not Canadian for your data.

## Related posts

- [Check what your AI plan does with your data]({{< relref "check-what-your-ai-plan-does-with-your-data.md" >}})
- [Grants will need a line for tokens]({{< relref "token-allocations-for-researchers.md" >}})
