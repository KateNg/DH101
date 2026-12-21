---
layout: default
title: "Home"
permalink: /
description: "Kate Nguyen's Digital Humanities 101 portfolio, weekly makes, and reflections."
---

<!-- Hero Section -->
<div class="hero-banner">
  <span class="hero-tagline">DH 101 • FALL 2026 • Denison University</span>
  <h1 class="hero-title">DIGITAL HUMANITIES PORTFOLIO</h1>
  <p class="hero-subtitle">
    Hi, I’m <strong>Kate Nguyen</strong>. This space documents my process throughout the course, bringing together all of my weekly Makes, reflections, and my own thoughts on AI 
  </p>
  <div class="hero-actions">
    <a href="{{ '/pages/about.html' | relative_url }}" class="btn btn-outline">
      👤 About Me
    </a>
    <a href="{{ '/makes/week01.html' | relative_url }}" class="btn btn-outline">
      🛠️ Explore Weekly Makes
    </a>
  </div>
</div>

<!-- Portfolio Feature Cards -->
<section>
  <h2>Portfolio Highlights & Coursework</h2>
  <p class="lead-text">
    Browse my weekly experimental builds and critical essays created throughout Digital Humanities 101.
  </p>

  <div class="card-grid">
    <div class="feature-card">
      <div class="feature-card-icon">🛠️</div>
      <h3 class="feature-card-title">Weekly Makes</h3>
      <p class="feature-card-desc">
        Thirteen hands-on artifacts deconstructing digital media—from reverse engineering software to generative art, network visualization, and game design.
      </p>
      <a href="{{ '/makes/week01.html' | relative_url }}" class="feature-card-link">
        Browse Makes &rarr;
      </a>
    </div>

    <div class="feature-card">
      <div class="feature-card-icon">✍️</div>
      <h3 class="feature-card-title">Weekly Reflections</h3>
      <p class="feature-card-desc">
        Weekly critical writing investigating authorship, algorithmic bias, AI labor, environmental impacts, and utopian vs. dystopian futures.
      </p>
      <a href="{{ '/reflections/week01.html' | relative_url }}" class="feature-card-link">
        Read Reflections &rarr;
      </a>
    </div>

    <div class="feature-card">
      <div class="feature-card-icon">💡</div>
      <h3 class="feature-card-title">About Me</h3>
      <p class="feature-card-desc">
        An introduction to my background, scholarly interests in digital studies, and my learning goals for this semester.
      </p>
      <a href="{{ '/pages/about.html' | relative_url }}" class="feature-card-link">
        Learn More &rarr;
      </a>
    </div>
  </div>
</section>

<hr>

<!-- Ethical & Pedagogical Commitments -->
<section>
  <h2>Course Policies & Methodologies</h2>
  <h3>How I Use AI</h3>
  <p>When I use AI in my work, I try to treat it as a tool for brainstorming, formatting, or generating specific visual pieces, not something that replaces my own thinking or writing. For example, in my Make 12 project, I wrote the diary entry myself and only used ChatGPT to generate the visual diary page, and I made sure to clearly attribute both parts. I also rely on tools like this when I get stuck troubleshooting VS Code, Git, or Kumu styling, while still making the final decisions on structure and what I actually want to say. Keeping clear boundaries and being upfront about where AI helped (and where it didn't) matters to me, especially since a lot of my reflections in this course are about how easily people can get too comfortable leaning on AI for everything.</p>

  <h3>Accessibility</h3>
  <p>I want my projects and this portfolio to be easy to read and navigate for anyone looking at them, regardless of how they access the web. On my AI hardware supply chain map in Kumu, I used both distinct colors and distinct shapes for every stage, like orange circles for raw materials, blue squares for wafers and substrates, purple diamonds for design and equipment, red rounded squares for manufacturing and memory, and green hexagons for end products and AI labs, so the information doesn't depend on color alone. I also paired the visual map with a written alternative text summary describing the 21 nodes and their directional flow for screen-reader users. On this site, I'm sticking to clean Markdown structure, clear headings, and high-contrast layouts so the writing stays readable.</p>

  <h3>Sustainability</h3>
  <p>Working on the AI hardware supply chain map really changed how I think about the physical footprint behind digital tools. Before mapping those 21 nodes, from quartz, copper, and rare earth mines to TSMC, hyperscale data centers, and AI labs, it was easy to treat AI like something weightless sitting in the cloud. Seeing how much extraction, water, energy, and specialized manufacturing goes into a single GPU made me more aware of how resource-heavy modern tech actually is, and how those costs are often pushed onto lower-income regions at the start of the chain. Building this portfolio as a lightweight, static GitHub Pages site using plain Markdown files instead of a heavy, complex web setup is one small way I'm trying to be more mindful about keeping my own corner of the web simple.</p>
</section>

