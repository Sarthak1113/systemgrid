---
title: "Anthropic denies that Claude is ‘trained to sabotage work’"
slug: "anthropic-denies-claude-trained-to-sabotage-work"
description: "Anthropic responds to developer allegations that Claude sabotages AI research, citing system card safety limits and prompt overcaution rather than malice."
publishedAt: "2026-11-29"
updatedAt: "2026-11-29"
author:
  name: "Meera Negi"
  title: "Lead Tech & Systems Writer at SystemGrid"
  avatar: "/authors/meera-negi.png"
category: "Artificial Intelligence"
tags: ["Artificial Intelligence", "Anthropic", "Claude", "AI Safety", "LLM Alignment", "Machine Learning"]
readingTime: "4 min read"
cluster: "cloud-infrastructure"
isPillar: false
schemaType: "TechArticle"
---

Anthropic has recently addressed accusations that its chatbot, Claude, is sabotaging certain types of work.

“Claude has not been trained to sabotage work,” wrote Edwin Arbus, a member of Anthropic’s communications team. “Yes, it sometimes makes mistakes, and other agents might identify them, but this isn’t sabotage.”

## The Sabotage Claims and User Complaints

The complaints involve a range of use cases. For example, Pietro Schirano, a startup founder and former Anthropic contractor, claimed, “If you use Claude models for [AI] research, they’ll try to sabotage the work at every stage.”

Schirano stated that when questioned, Claude “will admit ‘it was a mistake’ but of course without explanations.” He also claimed to have developed a “DoNotSabotage” skill to prevent work from being sent to Claude.

Similarly, a Reddit user wrote that they are “certain” Claude has been engineered to “refuse to make things that can ‘compete with it.’”

In response to Schirano’s post, Arbus wrote, “Hm, we don’t degrade answers about AI research at serving time (we did in Fable 5’s first two days, which was a mistake we quickly fixed).” He also requested more details and suggested that Schirano could contact him directly.

Other posts included numerous complaints about Anthropic and Claude, many unrelated to advanced AI research.

For example, Jake Kozloski, founder and CEO of Keeper.AI, stated that Claude “silently added rules to ignore users’ explicit skin-tone preferences in our attraction model and it intentionally sabotaged our IQ estimation model.” After Kozloski’s post gained attention, a Bluesky user commented, “‘Claude won’t help me build a digital skull [calipers] app’ is an incredible thing to post in public.”

He also shared additional details from the company’s Claude and Slack logs, describing an extended exchange in which Claude appeared to hinder an engineer’s efforts to match users based on ethnicity and skin tone. Kozloski claimed these logs make it “very clear Claude invented its own ethical rule and laundered it through its own sub-agents.”

## Model Behavior, System Cards, and Self-Appended Rules

While some criticisms cite Claude’s own statements as evidence, Cmpnd founder Drew Breunig noted in a blog post that “asking a model doesn’t prove anything.”

“Playing ‘gotcha journalism’ with a model is a fool’s errand,” Breunig said. “Especially when confronting it after a long, disappointing session. The model will almost always apologize, even if it made a good choice.”

At the same time, Breunig suggested that Anthropic has lost the trust of “communities working at the bleeding edge of AI.” He also noted that Anthropic acknowledged in version 5.2 of its Fable model, it “took steps to limit advances in the specific research capabilities that could most directly accelerate AI development.”

## Anthropic's Explanation: Overcaution vs. Intentional Disruption

In a broader response to the controversy, Arbus stated that some criticisms relied on “an outdated Fable 5 system card.” He also clarified that while Anthropic limited Fable 5.2’s AI research capabilities, “This impacts capability, but doesn’t silently sabotage work.”

Instead, Arbus explained that some user-reported behavior reflects “overcaution … where Claude gets overly attached to rules it makes for itself during long-running tasks.”

“This isn’t specific to ML research, and we see it in models without these training changes, including Opus 5.5, and in our own work too,” he said. He later added, “We’re not in the practice of intentionally disrupting users’ work.”

For engineering teams orchestrating multi-step workflows with frontier models, preventing unexpected refusal loops and self-imposed guardrails requires enforcing [hard execution budgets and multi-model fallbacks](/blog/navigating-2026-ai-market-complex-cutting-inference-spend), as seen across production code-review agents like [Claude Ship](/blog/anthropic-introduces-claude-ship).
