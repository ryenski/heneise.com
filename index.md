---
layout: home
title: "Ryan Heneise"
description: Principal Software Engineer
summary: Ryan Heneise, principal software engineer. I help small businesses get real work out of AI, on twenty years of Ruby on Rails.
---

<section class="wrap hero">
  <div class="hero-top">
    <div class="hero-titles">
      <h1 class="display">Ryan<span class="l2">Heneise</span></h1>
      <p class="hero-lede">I help small businesses get real work out of AI. Twenty years of full-stack Rails underneath.</p>
    </div>
    <img
      class="portrait"
      src="{{ "/assets/images/portrait.webp" | relative_url }}"
      srcset="{{ "/assets/images/portrait-sm.webp" | relative_url }} 280w, {{ "/assets/images/portrait.webp" | relative_url }} 560w"
      sizes="(min-width: 62rem) 15rem, 9rem"
      alt="Ryan Heneise"
      width="560"
      height="560"
    >
  </div>

  {%- comment -%}
    Availability line. Sits right under the hero's opening block so it is the
    first thing after the name and lede, framed by the same 1px hairlines the
    sections use. Links go to the GitHub profile and the site's own email.
  {%- endcomment -%}
  <aside class="availability" aria-label="Availability">
    <p class="availability-text">
      I'm open to contract and full-time engagements in AI automation, Ruby on Rails, <br class="availability-break">and full&#8209;stack engineering.
      <span class="availability-links">
        <a class="link" href="https://github.com/ryenski">GitHub</a>
        <span class="availability-sep" aria-hidden="true">·</span>
        <a class="link" href="mailto:ryan@heneise.com">Get in touch</a>
      </span>
    </p>
  </aside>

  <div class="hero-body">
    <div class="prose">
      <p>I have spent two decades building web applications end to end: shaping the product, drawing the schema, writing the CSS, carrying the pager. I fell for Ruby on Rails the year it arrived and never really left, and the 37signals way of working came along with it.</p>
      <p>I run projects on <a href="https://basecamp.com/shapeup">Shape Up</a>, fixed time and variable scope, because that is how large things actually get finished. Along the way I founded <a href="https://memberdrive.org">MemberDrive</a>, a fundraising platform, and <a href="https://donortools.com">Donor Tools</a>, one of the first web-based donor management systems for nonprofits, and Booster Stage, a web development agency.</p>
    </div>
  </div>
</section>

<section class="wrap section" id="clients">
  <div class="section-head">
    <h2 class="section-title">A few of the companies I have worked with.</h2>
    <p class="section-note">Product work, platform work, and a fair amount of unglamorous accounting logic.</p>
  </div>
  <ul class="clients">
    <li><span class="name">Unwaste My Time</span><span class="yrs meta">Since 2026</span></li>
    <li><span class="name">Gierd</span><span class="yrs meta">2024-26</span></li>
    <li><span class="name">Booster Stage</span><span class="yrs meta">2004-19</span></li>
    <li><span class="name">MemberDrive</span><span class="yrs meta">Since 2022</span></li>
    <li><span class="name">Dime Giving</span><span class="yrs meta">2019-22</span></li>
    <li><span class="name">Swan Bitcoin</span><span class="yrs meta">2022</span></li>
    <li><span class="name">CareGrove</span><span class="yrs meta">2020</span></li>
    <li><span class="name">Donor Tools</span><span class="yrs meta">2007-14</span></li>
    <li><span class="name">Biola University</span><span class="yrs meta">2003-2004</span></li>
  </ul>
</section>

<section class="wrap section" id="projects">
  <div class="section-head">
    <h2 class="section-title">Recent projects.</h2>
    <p class="section-note">Things I am building, funding, or keeping the books for right now.</p>
  </div>

  <div class="works">
    <article class="work">
      <h3>Unwaste My Time</h3>
      <p class="role meta">AI Concierge for Business Owners</p>
      <p class="desc prose">Helping small business owners get more time back, make more money, and have happer customers using AI automation tools. <a href="https://unwastemytime.com">unwastemytime.com</a></p>
    </article>

    <article class="work">
      <h3>Lead Radish</h3>
      <p class="role meta">Phone answering for local businesses</p>
      <p class="desc prose">A phone answering and lead follow-up service for East Texas local service businesses and independent agents. It answers calls, texts back missed callers, and captures lead details so owners don't miss leads while they're working. <a href="https://leadradish.com">leadradish.com</a></p>
    </article>

    <article class="work">
      <h3>Diurnum</h3>
      <p class="role meta">Founder · Rails</p>
      <p class="desc prose">An open-source, local-first alternative to QuickBooks, built for people who keep their own books and would rather not rent their ledger by the month. <a href="https://diurnum.app">diurnum.app</a></p>
    </article>

    <article class="work">
      <h3>MemberDrive</h3>
      <p class="role meta">Founder · Rails</p>
      <p class="desc prose">A crowdfunding platform that turns one-time donors into engaged members, with recurring giving, a donor CRM, and matching gifts under one roof. <a href="https://memberdrive.org">memberdrive.org</a></p>
    </article>

    <article class="work">
      <h3>Chesterton Academy of Tyler</h3>
      <p class="role meta">Board Treasurer</p>
      <p class="desc prose">A classical high school in the Catholic tradition. I sit on the board as Treasurer. <a href="https://chestertontyler.org">chestertontyler.org</a></p>
    </article>

    <article class="work">
      <h3>Saint Joseph the Worker Capital Campaign</h3>
      <p class="role meta">Fundraising Committee</p>
      <p class="desc prose">Served on the fundraising committee for a parish building campaign. <a href="https://traditionandbeauty.com">traditionandbeauty.com</a></p>
    </article>

    <article class="work">
      <h3>Ragtime Ranch Family Farm</h3>
      <p class="role meta">Writing</p>
      <p class="desc prose">Notes from a family farm, written on the days the animals allow it. <a href="https://ragtimeranch.substack.com">ragtimeranch.substack.com</a></p>
    </article>
  </div>
</section>

<section class="wrap section" id="portfolio">
  <div class="section-head">
    <h2 class="section-title">Selected screens, 2010-2026.</h2>
    <p class="section-note">{{ site.data.work | size }} screens from shipped products. Select any one to view it full size; arrow keys move through the set.</p>
  </div>
  {% include portfolio.html %}
</section>

<section class="wrap section" id="work">
  <div class="section-head">
    <h2 class="section-title">Recent work history.</h2>
    <p class="section-note">The long version lives on the <a class="link" href="{{ "/resume" | relative_url }}">résumé</a>.</p>
  </div>

  <div class="index">
    <article class="entry">
      <p class="num meta"><span class="mark">Since 2024</span></p>
      <div class="body">
        <h3>Gierd, Inc.</h3>
        <p class="desc prose">Principal Software Engineer. Marketplace orchestration, syndication, and competitive pricing intelligence for brands selling across Amazon, eBay, and Walmart. <a href="https://gierd.com">gierd.com</a></p>
      </div>
      <p class="side meta"><span class="role mark">Current</span></p>
    </article>

    <article class="entry">
      <p class="num meta">2023-24</p>
      <div class="body">
        <h3>SRS Acquiom</h3>
        <p class="desc prose">Senior software engineer on a virtual data room platform serving the M&amp;A industry. <a href="https://srsacquiom.com">srsacquiom.com</a></p>
      </div>
      <p class="side meta"><span class="role">Senior Engineer</span></p>
    </article>

    <article class="entry">
      <p class="num meta">2022</p>
      <div class="body">
        <h3>Swan Bitcoin</h3>
        <p class="desc prose">Senior full-stack engineer building swanbitcoin.com for individual and institutional investors. <a href="https://swanbitcoin.com">swanbitcoin.com</a></p>
      </div>
      <p class="side meta"><span class="role">Senior Engineer</span></p>
    </article>

    <article class="entry">
      <p class="num meta">2019-22</p>
      <div class="body">
        <h3>Dime Giving</h3>
        <p class="desc prose">Wrote the first line of code and led the team, building an online donation platform on a double-entry accounting core. <a href="https://dimegiving.com">dimegiving.com</a></p>
      </div>
      <p class="side meta"><span class="role">Lead Developer</span></p>
    </article>

    <article class="entry">
      <p class="num meta">2004-19</p>
      <div class="body">
        <h3>Booster Stage</h3>
        <p class="desc prose">Founded and grew a web development agency delivering custom software on Shape Up cycles, from a solo operation to a team. <a href="https://boosterstage.com">boosterstage.com</a></p>
      </div>
      <p class="side meta"><span class="role">Founder</span></p>
    </article>

    <article class="entry">
      <p class="num meta">2007-14</p>
      <div class="body">
        <h3>Donor Tools</h3>
        <p class="desc prose">One of the first modern web-based donor management and online donation systems for nonprofits, grown to over 600 customers. <a href="https://donortools.com">donortools.com</a></p>
      </div>
      <p class="side meta"><span class="role">Founder</span></p>
    </article>

  </div>
</section>
