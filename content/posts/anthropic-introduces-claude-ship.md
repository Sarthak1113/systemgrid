---
title: "Anthropic Claude Ship: AI Agents to Review, Fix & Approve PRs"
slug: "anthropic-introduces-claude-ship"
description: "Anthropic announces Claude Ship, a suite of AI agents automating GitHub pull request reviews, bug fixes, and policy-driven code approvals."
publishedAt: "2026-11-24"
updatedAt: "2026-12-03"
author:
  name: "Meera Negi"
  title: "Lead Tech & Systems Writer at SystemGrid"
  avatar: "/authors/meera-negi.png"
category: "Artificial Intelligence"
tags: ["Artificial Intelligence", "Anthropic", "Claude Ship", "DevOps", "AI Agents", "Code Review"]
readingTime: "4 min read"
cluster: "cloud-infrastructure"
isPillar: false
schemaType: "TechArticle"
faqs:
  - question: "What is Claude Ship?"
    answer: "Claude Ship is Anthropic's suite of AI software engineering agents that automates pull request reviews, CI issue resolution, and policy-driven code approvals for GitHub repositories. It combines the generally available Code Review tool with two beta agents, PR Steward and Claude Approvals."
  - question: "How does Claude Ship work?"
    answer: "Claude Ship processes pull requests across three stages: Code Review analyzes proposed changes at Quick, Standard, or Deep tiers; PR Steward fixes failing CI checks, merge conflicts, and review feedback; and Claude Approvals evaluates repository-level natural language policies to approve or escalate changes to human reviewers."
  - question: "What is the difference between Claude Ship and Claude Code?"
    answer: "Claude Code helps developers write and generate code, while Claude Ship automates everything after a pull request is opened—reviewing diffs, resolving CI failures and merge conflicts, and applying team-defined approval policies before code merges."
  - question: "Which plans and repositories support Claude Ship?"
    answer: "Anthropic is rolling out Claude Ship to Claude Team and Enterprise plans for GitHub repositories. Code Review is already generally available, while PR Steward and Claude Approvals are launching in beta."
  - question: "How can teams safely test Claude Approvals?"
    answer: "Because PR Steward and Claude Approvals are in beta, Anthropic recommends running Claude Approvals in observe-only mode first, starting with a single repository, configuring monthly spending limits, and defining explicit rules for human escalation."
---

Anthropic is moving from having [Claude](https://www.anthropic.com/claude) write code to helping engineering teams decide when changes are ready to ship. Announced on Monday for Claude Team and Enterprise GitHub repositories, Claude Ship is a suite of AI agents that automates pull request reviews, CI fixes, and policy-driven approvals.

## What is Claude Ship?

Claude Ship is Anthropic's suite of AI software delivery agents designed to automate post-pull-request workflows on GitHub. It pairs the generally available Code Review tool with two beta agents—PR Steward and Claude Approvals—so teams can automatically diagnose failing checks, resolve merge conflicts, and approve routine code changes against repository-defined policies.

The latter is the more interesting part of this new set of tools, as AI coding tools have already offered code review features. What’s notable about Claude Ship is not just that it can review proposed code changes and identify and address problems, but that it also includes an agent that can approve code changes automatically based on policies set by a development team.

The launch comes at a time when AI coding agents have become increasingly capable of generating substantial amounts of code, creating bottlenecks in reviewing and approving code changes before they go live. With Claude Ship, the idea is to automate even more of the development process by delegating approval authority to an AI agent.

“Most teams want a person to approve every change, and that’s easy to keep up with when people write every line. But a lot of developers build with agents now,” a company blog post explains. “On the Claude Code team, Claude writes most of our code, and we wanted everything after the PR to move that fast too.”

## Claude Ship Components & Availability

Claude Ship is launching in beta, allowing early adopters to use it to review pull requests (PRs), and then decide what’s ready to merge.

| Component | Status | Primary Responsibility | Key Controls & Output |
|---|---|---|---|
| **Code Review** | Generally Available | Analyzes pull request diffs and flags issues | Supports `Quick`, `Standard`, and `Deep` review tiers |
| **PR Steward** | Beta | Fixes failing CI checks, merge conflicts, and Code Review feedback | Comments after every push with change summaries and rollback steps |
| **Claude Approvals** | Beta | Evaluates pull requests for automated merge approval | Reads natural-language policy files in the repo and escalates exceptions to humans |

## How Claude Ship Automates Pull Request Workflows

The new offering consists of Code Review, which is already generally available, and two new agents now in beta: PR Steward and Claude Approvals. PR Steward focuses on addressing issues such as failing CI checks, merge conflicts, and feedback from Code Review. It also comments after every push on what it changed and how to roll it back, if needed.

Claude Approvals then applies an approval policy that the team writes as a file in the repository. This approval process can incorporate various signals, including Code Review findings or the company’s own classifiers, with policies written in natural language.

For engineering organizations running automated multi-agent pipelines, pairing these repository policies with [hard execution budgets and multi-model routing](/blog/navigating-2026-ai-market-complex-cutting-inference-spend) helps keep automated review loops predictable, especially when mitigating agent [overcaution in long-running workflows](/blog/anthropic-denies-claude-trained-to-sabotage-work).

## Claude Ship vs. Claude Code

While Claude Code focuses on authoring and editing code inside developer workflows, Claude Ship targets the bottlenecks that appear after a pull request is opened. As AI coding assistants accelerate code generation, human review queues become the limiting step before deployment; Claude Ship extends automation across review, remediation, and policy-governed sign-off.

## Safety Controls, Review Tiers, and Rollout

Because the offering is still in beta, Anthropic suggests running the approval functionality in observe-only mode first. Teams can also start with just one repository and set monthly spending limits to better control the process.

Anthropic says teams will also remain in control of where Claude Ship runs, which review settings to use (e.g., Quick, Standard, or Deep), and which changes should be escalated to a human for a decision.

Claude Ship is rolling out to Claude Team and Enterprise plans for GitHub repositories. Code Review is generally available, while PR Steward and Claude Approvals are in beta.

## Frequently Asked Questions (FAQs)

**1. What is Claude Ship?**

Claude Ship is Anthropic's suite of AI agents—Code Review, PR Steward, and Claude Approvals—that automates pull request reviews, fixes failing CI checks and merge conflicts, and approves routine code changes based on team policies.

**2. How does Claude Ship work?**

Code Review inspects proposed pull requests using Quick, Standard, or Deep settings. PR Steward resolves CI errors, merge conflicts, and review comments while documenting rollback instructions on each push. Claude Approvals then evaluates Code Review findings, classifiers, and natural-language repository policy files to approve or escalate the PR.

**3. What is the difference between Claude Ship and Claude Code?**

Claude Code focuses on writing and modifying code, whereas Claude Ship automates post-PR delivery workflows—reviewing diffs, fixing integration issues, and enforcing automated merge approval rules.

**4. Which plans and repositories support Claude Ship?**

Claude Ship is rolling out on Claude Team and Enterprise plans for GitHub repositories. Code Review is generally available, while PR Steward and Claude Approvals are available in beta.

**5. How can teams safely test Claude Approvals?**

Anthropic recommends starting in observe-only mode on a single repository, configuring monthly spending limits, and explicitly defining which high-risk changes must escalate to a human reviewer.
