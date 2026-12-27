---
layout: default
title: AI Disclosure
description: >-
  How LegionForge uses AI tools to build its software and this site, what they
  do, what they don't, and how a human reviews the work.
permalink: /ai-disclosure/
---

<section class="hero">
  <div class="hero-inner">
    <div class="badge">AI DISCLOSURE</div>
    <h1>How we use <span>AI</span></h1>
    <p class="tagline">LegionForge is built with a lot of help from AI. Here is what that means.</p>
  </div>
</section>

<section>
  <div class="container container-narrow">
    <p class="section-eyebrow">Overview</p>
    <h2 class="section-title">Built in collaboration with AI</h2>
    <p>
      LegionForge is a one-person project. <a href="https://github.com/jp-cruz">JP Cruz</a>
      decides what gets built, how it should work, and what gets published. AI tools do
      a large share of the drafting and implementation, and JP reviews the result before it ships.
    </p>
    <p>
      Much of the code in LegionForge repositories, and the text of this site, was written
      with AI assistance. Commits made with Claude Code carry a
      <code>Co-Authored-By</code> trailer where one was kept.
    </p>
  </div>
</section>

<section>
  <div class="container container-narrow">
    <p class="section-eyebrow">Tools</p>
    <h2 class="section-title">What the tools do</h2>
    <ul>
      <li>
        <strong><a href="https://claude.ai/">Claude</a> (Anthropic) and Codex (OpenAI).</strong>
        The main assistants, used for brainstorming, research and development, project
        management, verification and testing.
      </li>
      <li>
        <strong><a href="https://row-bot.ai">RowBot</a>, <a href="https://hermes-agent.nousresearch.com/">Hermes</a>,
        Paperclip and Herdr.</strong>
        Used as work surfaces and as validation agents.
      </li>
      <li>
        <strong><a href="https://huggingface.co/Qwen">Qwen</a>, <a href="https://www.inceptionlabs.ai/">InceptionLabs</a>,
        <a href="https://www.cerebras.ai/">Cerebras</a>, <a href="https://openrouter.ai/">OpenRouter</a>.</strong>
        Minor contributors, used mostly for testing, including with LegionForge's own
        <a href="/hermes-tool-test-suite/">hermes-tool-test-suite</a>.
      </li>
    </ul>
  </div>
</section>

<section>
  <div class="container container-narrow">
    <p class="section-eyebrow">Human review</p>
    <h2 class="section-title">What JP does</h2>
    <ul>
      <li>Provides the project vision.</li>
      <li>Does continued UI/UX testing.</li>
      <li>Spot-checks source code and security features.</li>
      <li>Reviews and tests public postings and version releases before they go out.</li>
    </ul>
    <p>
      AI does the research and development, A/B testing, code reviews (with JP assisting),
      red-teaming, documentation and public posting. Changes also go through GitHub pull
      requests and the shared CI workflows in <a href="/dev-rig/">dev-rig</a> (tests,
      linting, and security scanning).
    </p>
    <p>
      AI-written code can be wrong in ways that look right. Treat LegionForge software like
      any other open-source software: read it, test it, and report problems.
    </p>
  </div>
</section>

<section>
  <div class="container container-narrow">
    <p class="section-eyebrow">Limits</p>
    <h2 class="section-title">What stays human</h2>
    <p>
      AI is involved at nearly every step, so it is easier to say what stays with a person:
    </p>
    <ul>
      <li>JP sets the direction of the project.</li>
      <!-- PROPOSED, awaiting JP's confirmation -->
      <li><em>[Proposed, JP to confirm:]</em> Public postings and version releases are reviewed and tested by JP before they go out.</li>
    </ul>
  </div>
</section>

<section>
  <div class="container container-narrow">
    <p class="section-eyebrow">Errors</p>
    <h2 class="section-title">Found a mistake?</h2>
    <p>
      Please open an issue on <a href="https://github.com/LegionForge">GitHub</a> or write to
      <a href="mailto:info@legionforge.org">info@legionforge.org</a>. Security problems go to
      <a href="mailto:security@legionforge.org">security@legionforge.org</a>.
    </p>
  </div>
</section>
