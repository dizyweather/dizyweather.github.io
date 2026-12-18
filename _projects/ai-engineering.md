---
layout: page
title: LLM-Powered Robot Navigation
description: "Josh Haskins and Daniel Zhu · CU Boulder · Fall 2026"
card_meta: "Fall 2026 · AI Engineering"
card_description: "Can a language model beat our Sentry robot’s decision tree in a 3v3 match?"
img: assets/img/ai-engineering/sentry-replay.gif
img_static: assets/img/ai-engineering/sentry-repair.png
img_alt: "A 3v3 simulation showing the red Sentry’s route between the capture point and its repair zone."
avoid_scaling: true
importance: 2
category: work
permalink: /projects/ai-engineering/
related_publications: false
_styles: |
  .sentry h2 { margin: 2.25rem 0 .85rem; }
  .sentry .techniques { margin: 1.5rem 0; padding: 1rem 0; border-block: 1px solid var(--global-divider-color); }
  .sentry .techniques h2 { margin: 0 0 .65rem; font-size: .85rem; font-weight: 600; letter-spacing: .06em; text-transform: uppercase; }
  .sentry .techniques ul { display: grid; grid-template-columns: repeat(3, 1fr); gap: .75rem 1.5rem; list-style: none; padding: 0; margin: 0; }
  .sentry .techniques li { font-size: .9rem; }
  .sentry .techniques a { display: block; width: fit-content; font-size: 1.05rem; font-weight: 600; }
  .sentry table { width: 100%; font-variant-numeric: tabular-nums; margin: 1.25rem 0; }
  .sentry th, .sentry td { padding: .6rem .4rem; border-bottom: 1px solid var(--global-divider-color); }
  .sentry th:not(:first-child), .sentry td:not(:first-child) { white-space: nowrap; }
  .sentry thead { background: var(--global-code-bg-color); }
  .sentry .poster { border: 1px solid var(--global-divider-color); cursor: zoom-in; }
  .sentry .prompt-order, .sentry .agreement { display: grid; gap: .6rem 1rem; align-items: center; margin: 1.25rem 0; font-size: .95rem; }
  .sentry .prompt-order { grid-template-columns: auto 1fr; }
  .sentry .prompt-order div { display: flex; gap: .3rem; }
  .sentry .prompt-order span { flex: 1; padding: .65rem .15rem; text-align: center; border-radius: .25rem; background: var(--global-code-bg-color); border: 1px solid var(--global-divider-color); }
  .sentry .prompt-order .cached { background: var(--global-tip-block-bg); color: var(--global-tip-block-text); border-color: var(--global-tip-block); }
  .sentry .agreement { grid-template-columns: auto 1fr auto; font-variant-numeric: tabular-nums; }
  .sentry .agreement div { background: var(--global-divider-color); }
  .sentry .agreement span { display: block; height: .65rem; background: var(--global-theme-color); }
  @media (max-width: 700px) {
    .sentry .techniques ul { grid-template-columns: 1fr; }
  }
  @media (max-width: 520px) {
    .sentry th, .sentry td { font-size: .875rem; }
    .sentry .prompt-order { grid-template-columns: 1fr; gap: .35rem; font-size: .85rem; }
    .sentry .prompt-order div { margin-bottom: .5rem; }
  }
---

<div class="sentry" markdown="1">

Our [CU Robotics](https://curobotics.net/) Sentry retreats for repairs below 60% health. Could a language model make a better call? Josh Haskins and I explored that question for our final project in [CSCI 5942, AI Engineering](https://csci5942.github.io/), a graduate course on building and evaluating language models.

<nav class="techniques" aria-labelledby="key-techniques">
  <h2 id="key-techniques">Key techniques</h2>
  <ul>
    <li><a href="#prompt-caching">Prompt Caching</a>Llama reached an 80% cache hit rate.</li>
    <li><a href="#prompt-iteration">Prompt Iteration</a>Qwen’s win rate rose from 5.5% to 59.5%.</li>
    <li><a href="#llm-as-a-judge">LLM as a Judge</a>Mistral matched 45 of my 60 ratings.</li>
  </ul>
</nav>

<div>
  <a href="{{ '/assets/img/ai-engineering/arc-poster.png' | relative_url }}" class="d-block" aria-label="Open the full-resolution project poster">
    {% include figure.liquid path="assets/img/ai-engineering/arc-poster.png" class="poster img-fluid rounded" width="3240" height="2160" sizes="(min-width: 930px) 900px, 95vw" alt="How Well Do LLMs Navigate a Projectile Launching Robot? Our poster covers the ARC simulator, model evaluation and match results summarized below." %}
  </a>
</div>
<p class="caption">
  <a href="{{ '/assets/img/ai-engineering/arc-poster.png' | relative_url }}">View full-size poster</a>
  &nbsp;·&nbsp;
  <a href="{{ '/assets/pdf/ai-engineering-poster.pdf' | relative_url }}" download>Download poster (PDF)</a>
</p>

## Match results

We tested each strategy in the same **200 simulated matches** of ARC’s 3v3 capture game. Our health-based decision tree and a more complex set of rules each won **85.5%**. Our best LLM, Qwen3.5-9B, won **59.5%**.

We ran Qwen, GLM, and Llama at 16, 8, and 4 bits. Quantization cut memory use by up to 64%. Median response times ranged from 0.13 to 0.44 seconds on an RTX A6000.

## How the Sentry navigated

Every two simulated seconds, our Python harness sent the Sentry’s observations to the LLM and checked its choice against 12 legal destinations. Our 2D simulator paused for each reply, then handled pathfinding, aiming, and firing.

<div class="row align-items-center">
<div class="col-md-6">
  {% include figure.liquid path="assets/img/ai-engineering/sentry-repair.png" class="img-fluid rounded" width="960" height="640" sizes="(min-width: 768px) 435px, 95vw" zoomable=true alt="The red Sentry is circled in mint. Its dashed route leaves the center, goes around a wall, and ends in the left repair zone." %}
</div>
<div class="col-md-6" markdown="1">

With **180 of 400 health** left, the Sentry followed the decision tree’s rule and headed home.

An LLM could request the same trip with `{"destination":"rearm_zone"}`.

[Watch the simulation (9-second GIF)]({{ page.img | relative_url }})

</div>
</div>

## Prompt Caching

We learned about prompt caching in class and wanted to use it to save time across hundreds of thousands of navigation decisions.

vLLM’s **prefix cache** lets it reuse the attention keys and values it computes for identical opening tokens. Our first prompt put the game clock before the arena map, so even a change from 282 to 280 seconds forced vLLM to process the same map again.

We moved the map, rules, and destination coordinates into a fixed system message that vLLM could cache. Only the live observations and distances changed with each request.

<figure>
  <div class="prompt-order">
    <strong>Before</strong>
    <div><span>State</span><span>Map</span><span>Rules</span><span>Destinations</span></div>
    <strong>After</strong>
    <div><span class="cached">Map</span><span class="cached">Rules</span><span class="cached">Destinations</span><span>State</span></div>
  </div>
  <figcaption class="caption">Prefix cache hit rates reached <strong>66% for Qwen, 78% for GLM, and 80% for Llama</strong>.</figcaption>
</figure>

## Prompt Iteration

After respawning, the Sentry can’t capture until it returns for repairs. With our original prompt, the models spent about **50%** of each match in this weakened state, compared with **5%** for the scripted strategies.

We suspected the wording in **v4** made repairs sound unavailable. The flag `rearm_enabled: false` meant the Sentry couldn’t refill ammunition, yet its only repair destination was called `rearm_zone`.

In **v5a**, we renamed the flag to `ammo_refill_enabled`, labeled the repair zone explicitly, and put each rule on its own line. A new `counts_for_capture` flag told the model whether occupying the point would help its team.

In **v5b**, we added a single instruction to repair first if weakened or below 30% health, then return to the fight.

| Prompt                  |      Qwen |    Llama |
| ----------------------- | --------: | -------: |
| v4 · Original rules     |      5.5% |     5.0% |
| v5a · Clearer rules     |     55.0% |     6.0% |
| v5b · Added repair hint | **59.5%** | **1.0%** |

<p class="caption">Win rates at 16-bit precision over 200 matches per model and prompt.</p>

**Qwen gained 99 wins from clearer rules alone.** Knowing where to repair and when the Sentry could capture appears to have helped Qwen decide when to retreat, even before we suggested a health threshold.

With the repair hint, Qwen won 9 more matches and Llama won 10 fewer. Both models sent weakened Sentries home, but Llama sometimes retreated even at full health. It appeared to follow the advice too broadly, giving up time on the capture point for repairs it didn’t need.

## LLM as a Judge

In open-loop testing, each model chose where to drive in **55,563 recorded game states**. Nine configurations meant roughly **half a million decisions**, far too many for the two of us to review by hand.

We applied a technique from class by asking Mistral to rate a sample of decisions against a rubric. We hid which model made each choice.

Our first rubric penalized trips to resupply when ammo refills were disabled. We revised it to recognize that the same trip could restore health.

<figure>
  <div class="agreement">
    Judge vs. Daniel <div aria-hidden="true"><span style="width: 75%"></span></div> <strong>75%</strong>
    Josh vs. Daniel <div aria-hidden="true"><span style="width: 68.33%"></span></div> <strong>68%</strong>
  </div>
  <figcaption class="caption">How often Mistral and Josh matched my ratings on 60 independently reviewed decisions.</figcaption>
</figure>

With the repair hint, Mistral rated every sampled decision by a weakened Sentry as reasonable. Scoring healthy and weakened states separately helped us see when the same advice backfired.

</div>
