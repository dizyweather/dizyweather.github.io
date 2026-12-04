---
layout: page
title: "Senior Thesis: Prompt Workshop"
description: "2026 - Helping users clarify underdefined AI prompts"
card_meta: "Fall 2026 · In progress"
card_description: "Developing collaborative prompt refinement to bridge the AI prompting gap."
img: assets/img/senior-thesis/prompt-workshop-sample.gif
avoid_scaling: true
importance: 1
category: work-in-progress
related_publications: false
_styles: |
  .prompt-workshop-demo {
    display: block;
    width: 100%;
    height: 80vh;
    height: 80svh;
    min-height: 24rem;
    max-height: 50rem;
    margin-bottom: 1.5rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 0.5rem;
  }
---

Have you noticed that some people using LLMs get better results than others? Even when using the same model?
Well we have noticed this devide and theorize that it's not that novices don’t know what they want, but that they don’t know which details the model needs.

To bridge this gap, I'm developing the **Prompt Workshop**, which detects underdefined prompts and works with users to improve them. The proposed process helps users identify missing goals, context, and constraints, then refine their request through guided questions.

### Try Prompt Workshop

Here is an interactive prototype of how we want it to flow. You can try a photography website or biology study plan example, answer optional questions, and compare revisions to your prompt before sending it. The demo uses scripted suggestions and responses.

<iframe
  class="prompt-workshop-demo"
  src="{{ '/assets/html/prompt-workshop.html' | relative_url }}"
  title="Interactive Prompt Workshop demo"
  loading="lazy"
  sandbox="allow-scripts"
></iframe>

The project is in progress. I will add more grounded results when ready.
