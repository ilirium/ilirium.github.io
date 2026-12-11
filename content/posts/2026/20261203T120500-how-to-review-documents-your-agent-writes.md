---
title: "How to review documents your agent writes"
description: "Diffs work for code, but fall apart for documents an agent rewrites after each round of feedback. Reviewing changes one by one, as separate suggested edits, is a huge step up. Each edit sits on its own card, I accept it, reject it or ask for a rewrite right there, and I always know what changed."
date: 2026-12-03T12:05:00.000Z
series: ["ai-engineering-practices-specs-tooling-storage"]
---

How do you review the documents an agent writes for you? I keep running into the same thing: reviewing the changes an agent makes to Markdown documents is hard.

For code, diffs work fine. For prose, they fall apart.

Here's how it usually goes: the agent writes me a document, I ask a few clarifying questions, then ask it to fix a few things, and the agent rewrites the whole file. That's where the mess begins. I can't tell what was added, what was rewritten, and what just moved.

The diff between versions is such a tangle that I can't review it properly in a reasonable time. It would take a whole day.

What works better for me is Suggesting mode in Claude's document editor. Changes arrive as separate suggested edits, not as a new version of the file. I accept one, reject another, or ask Claude to rewrite a sentence to clarify meaning or add details.

I think this is where the next IDE comes from. Today's IDEs are built around reading code as text. With agents, most of my work is specs, plans and reviews, and a terminal or a chat can't show that well. I want to see which tasks are done and which version of the spec they were built against. We'll still open the code when it matters, the way we open the assembly when debugging. But most of the work will happen one level up.

How do you review long docs your agents write? What would your ideal tool for this look like?