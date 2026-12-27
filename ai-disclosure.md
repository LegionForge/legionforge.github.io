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
        <strong><a href="https://claude.ai/">Claude</a> (Anthropic).</strong>
        The main coding and writing assistant, used through Claude Code: code, tests,
        documentation, site pages, and cross-repo maintenance such as CI fixes and dependency updates.
      </li>
      <li>
        <strong><a href="https://chatgpt.com/">ChatGPT</a>, <a href="https://hermes-agent.nousresearch.com/">Hermes</a>,
        <a href="https://row-bot.ai">RowBot</a>.</strong>
        <em>[JP: describe what each is used for, e.g. second opinions, agent experiments, test subjects.]</em>
      </li>
      <li>
        <strong><a href="https://huggingface.co/Qwen">Qwen</a>, <a href="https://www.inceptionlabs.ai/">InceptionLabs</a>,
        <a href="https://www.cerebras.ai/">Cerebras</a>, <a href="https://openrouter.ai/">OpenRouter</a>.</strong>
        Models and inference providers. LegionForge's own tooling, such as the
        <a href="/hermes-tool-test-suite/">hermes-tool-test-suite</a>, is used to test how
        reliably they call tools. <em>[JP: confirm which of these are used for building versus only for testing.]</em>
      </li>
    </ul>
  </div>
</section>

<section>
  <div class="container container-narrow">
    <p class="section-eyebrow">Human review</p>
    <h2 class="section-title">How the work is checked</h2>
    <ul>
      <li>JP sets the direction and approves what is published.</li>
      <li>Changes go through GitHub pull requests and the shared CI workflows in <a href="/dev-rig/">dev-rig</a>
        (tests, linting, and security scanning) before they merge.</li>
      <li><em>[JP: state the review you actually do, e.g. whether you read every diff, and which projects, if any, get less review.]</em></li>
    </ul>
    <p>
      AI-written code can be wrong in ways that look right. Treat LegionForge software like
      any other open-source software: read it, test it, and report problems.
    </p>
  </div>
</section>

<section>
  <div class="container container-narrow">
    <p class="section-eyebrow">Limits</p>
    <h2 class="section-title">What AI doesn't do</h2>
    <ul>
      <li><em>[JP: list the boundaries that hold, e.g. images or logos not AI-generated, no AI-written security disclosures, no AI access to credentials or production systems. Only list what is true.]</em></li>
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
