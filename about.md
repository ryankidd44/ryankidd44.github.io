---
layout: page
title: About
permalink: /about/
---

<div class="about-content">
    <div class="about-section">
        <h3>Current Work</h3>
        <p>I lead <strong><a href="https://matsprogram.org">Machine Alignment, Transparency, and Security (MATS) Research</a></strong>, a research nonprofit that aims to solve the talent bottleneck in AI safety & security. We run fellowship programs that have supported 700+ people and output <a href="https://www.matsprogram.org/research">270+ research publications</a>, with offices in Berkeley, London, and Washington, DC. Our alumni have co-founded 50+ AI safety & security organizations and teams, including <a href="https://www.apolloresearch.ai">Apollo Research</a>, <a href="https://resolution.org">Resolution</a>, <a href="https://theorem.dev/">Theorem</a>, and <a href="https://fangcunleap.com/en/">Fangcun AI</a>.</p>
	<p>I co-founded the <a href="https://safeai.org.uk">London Initiative for Safe AI (LISA)</a>, the largest AI safety hub in the UK, and advise <a href="https://halcyonfutures.org">Halcyon Futures</a>, <a href="https://catalyze-impact.org">Catalyze Impact</a>, <a href="https://www.pivotal-research.org">Pivotal Research</a>, <a href="https://framefellowship.com">Frame Fellowship</a>, and more. As a <a href="https://manifund.org/RyanKidd">Manifund Regrantor</a>, I awarded over $490,000 to AI safety start-ups and projects and helped seed <a href="https://catalyze-impact.org/">Catalyze Impact</a>, <a href="https://timaeus.co/">Timaeus</a>, <a href="https://ai-safety-atlas.com/">AI Safety Atlas</a>, and many more. I serve on the boards of <a href="https://safeai.org.uk">LISA</a> and <a href="https://catalyze-impact.org">Catalyze Impact</a> in an unpaid capacity.</p>
    </div>

    <div class="about-section">
        <h3>Mission</h3>
        <p>I believe the development of transformative AI is one of the <a href="https://www.cold-takes.com/most-important-century/">most important events</a> in human history, and that we have a <a href="https://agi.goodheartlabs.com">narrow window</a> to <a href="https://www.science.org/doi/10.1126/science.adn0117">get the foundations right</a>. My focus is on scaling AI safety through building the organizations, talent pipelines, and infrastructure needed to ensure advanced AI systems are developed safely and for the benefit of all.</p>
    </div>

    <div class="about-section">
        <h3>Board & Advisory Positions</h3>
        <ul>
            {% for position in site.data.positions %}
            <li>
                <span class="position-title">{{ position.role }}</span>
                <span class="position-org">— {% if position.url %}<a href="{{ position.url }}">{{ position.organization }}</a>{% else %}{{ position.organization }}{% endif %}</span>
            </li>
            {% endfor %}
        </ul>
    </div>

    <div class="about-section">
        <h3>Background</h3>
        <p>Before MATS, I completed a PhD in physics at the University of Queensland, studying <a href="https://scholar.google.com/citations?user=krfonA0AAAAJ">signatures of quantum chaos in ultracold atomic systems</a>. I grew up on the Gold Coast, Australia and was a member of the <a href="https://en.wikipedia.org/wiki/Scouting">Scout Movement</a> for 20 years. I enjoy science fiction, latin dancing, and powerlifting.</p>
    </div>
</div>
