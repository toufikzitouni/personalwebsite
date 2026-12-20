<script>
  import info from "../values/info.json";
  import LinkIcon from "../components/LinkIcon.svelte";
  let active = "Experience";
  let mobileMenu;
  function closeMobileMenu(event) {
    if (mobileMenu?.open && !mobileMenu.contains(event.target)) {
      mobileMenu.open = false;
    }
  }
  function handleMenuKey(event) {
    if (event.key === 'Escape' && mobileMenu?.open) {
      mobileMenu.open = false;
      mobileMenu.querySelector('summary').focus();
    }
  }
  const companyIcons = {
    "Flock Safety": "flock.png",
    "Soundware Inc": "soundware.svg",
    "Discord Inc": "discord.svg",
    "Meta Inc (Facebook)": "meta.svg",
    "Udemy Inc": "udemy.svg",
    "Crunchyroll Inc": "crunchyroll.svg",
    "Twitter Inc": "twitter.svg",
    "Rakuten Kobo": "kobo.svg",
  };

  // Observe hidden tab panels too: their cards reveal when the tab becomes visible.
  function reveal(node) {
    const motion = window.matchMedia("(prefers-reduced-motion: reduce)");
    if (motion.matches || !("IntersectionObserver" in window)) return;
    node.classList.add("reveal-pending");
    const observer = new IntersectionObserver(
      (entries) => {
        if (entries.some((entry) => entry.isIntersecting)) {
          node.classList.add("is-revealed");
          observer.disconnect();
        }
      },
      { threshold: 0.08 },
    );
    observer.observe(node);
    const showWithoutMotion = () => {
      if (motion.matches) {
        node.classList.remove("reveal-pending");
        observer.disconnect();
      }
    };
    motion.addEventListener("change", showWithoutMotion);
    return {
      destroy() {
        observer.disconnect();
        motion.removeEventListener("change", showWithoutMotion);
      },
    };
  }
  const tabs = ["Experience", "Publications", "Projects", "Hobbies"];
  function moveTab(event, index) {
    let next;
    if (event.key === "ArrowRight") next = (index + 1) % tabs.length;
    if (event.key === "ArrowLeft")
      next = (index + tabs.length - 1) % tabs.length;
    if (event.key === "Home") next = 0;
    if (event.key === "End") next = tabs.length - 1;
    if (next !== undefined) {
      event.preventDefault();
      active = tabs[next];
      document.getElementById(`tab-${active.toLowerCase()}`).focus();
    }
  }
</script>

<svelte:window onclick={closeMobileMenu} onkeydown={handleMenuKey} />

<svelte:head>
  <title>Toufik Zitouni — Fullstack Engineer</title>
  <meta
    name="description"
    content="Toufik Zitouni, Fullstack Engineer. 15+ years of experience architecting systems, video streaming systems, and audio software. Explore experience, publications, projects, and music."
  />
</svelte:head>

<div class="portfolio">
  <a class="skip-link" href="#biography">Skip to content</a>
  <header class="site-header">
    <a class="wordmark" href="#biography" aria-label="Toufik Zitouni home"
      >Toufik<span>.</span></a
    >
    <nav class="desktop-navigation" aria-label="Main navigation">
      <a href="#biography">About Me</a>
      <a href="#resume">Experience</a>
      <a
        class="header-cv"
        href="/assets/files/document.pdf"
        target="_blank"
        rel="noreferrer"><LinkIcon name="download" />Download CV</a
      >
    </nav>
    <details class="mobile-menu" bind:this={mobileMenu}>
      <summary aria-label="Navigation menu">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
          <circle cx="5" cy="12" r="2" /><circle cx="12" cy="12" r="2" /><circle cx="19" cy="12" r="2" />
        </svg>
      </summary>
      <nav class="mobile-navigation" aria-label="Mobile navigation">
        <a href="#biography" onclick={() => mobileMenu.open = false}>About Me</a>
        <a href="#resume" onclick={() => mobileMenu.open = false}>Experience</a>
        <a href="/assets/files/document.pdf" target="_blank" rel="noreferrer" onclick={() => mobileMenu.open = false}><LinkIcon name="download" />Download Resume</a>
      </nav>
    </details>
  </header>

  <main>
    <section id="biography" class="biography section-wrap">
      <div class="bio-grid">
        <div class="portrait-wrap">
          <img
            class="portrait"
            src="/assets/images/me.jpg"
            alt="Toufik Zitouni"
          />
        </div>
        <div class="bio-copy">
          <p class="eyebrow">About Me</p>
          <h1>I'm Toufik Zitouni,<br />a Fullstack Engineer<span>.</span></h1>
          <p class="intro">
            15+ years of experience architecting systems, video streaming
            systems, and audio software.
          </p>
          <p>
            I've built mobile experiences at companies including Meta, Discord,
            Twitter, and Crunchyroll. As co-founder of Soundware, I bring
            engineering and music together through audio plugins and music
            creation tools for mobile and desktop.
          </p>
          <p>
            Outside of building software, you'll find me at the piano—exploring
            classical compositions and the music theory that inspires my work.
          </p>
          <dl class="bio-details">
            <div>
              <dt>Focus</dt>
              <dd>Agentic AI, Architect, Performance Optimization</dd>
            </div>
          </dl>
          <div class="bio-actions">
            <a
              class="primary-button"
              href="/assets/files/document.pdf"
              target="_blank"
              rel="noreferrer"><LinkIcon name="download" />Download CV</a
            >
            <div class="social-links">
              <a
                href="https://github.com/toufikzitouni"
                target="_blank"
                rel="noreferrer"><LinkIcon name="github" />GitHub</a
              ><a
                href="https://www.linkedin.com/in/toufik-zitouni-02a9a727/"
                target="_blank"
                rel="noreferrer"><LinkIcon name="linkedin" />LinkedIn</a
              >
            </div>
          </div>
        </div>
      </div>
    </section>

    <section
      id="resume"
      class="resume section-wrap"
      aria-labelledby="experience-heading"
    >
      <h2 id="experience-heading" class="eyebrow resume-label">Experience</h2>
      <div class="resume-tabs" role="tablist" aria-label="Portfolio sections">
        {#each tabs as tab, index}
          <button
            id={`tab-${tab.toLowerCase()}`}
            type="button"
            role="tab"
            aria-selected={active === tab}
            aria-controls={`panel-${tab.toLowerCase()}`}
            tabindex={active === tab ? 0 : -1}
            class:active={active === tab}
            onclick={() => (active = tab)}
            onkeydown={(event) => moveTab(event, index)}>{tab}</button
          >
        {/each}
      </div>
      {#each tabs as tab}
        <div
          id={`panel-${tab.toLowerCase()}`}
          role="tabpanel"
          aria-labelledby={`tab-${tab.toLowerCase()}`}
          tabindex="0"
          hidden={active !== tab}
        >
          {#if tab === "Experience"}
            <h3 class="panel-heading">Professional Experience</h3>
            <div class="timeline-grid">
              {#each info.experience as item}
                <article use:reveal class="resume-card timeline-card">
                  <p class="card-date">{item.startDate} — {item.endDate}</p>
                  <h4>
                    <a href={item.url} target="_blank" rel="noreferrer"
                      ><img
                        class="company-icon"
                        src={`/assets/icons/${companyIcons[item.company]}`}
                        alt=""
                        aria-hidden="true"
                      />{item.company}</a
                    >
                  </h4>
                  <p class="card-subtitle">{item.title}</p>
                  <p class="card-description">{item.description}</p>
                  <ul class="tags" aria-label="Technologies">
                    {#each item.tags as tag}<li>{tag}</li>{/each}
                  </ul>
                </article>
              {/each}
            </div>
          {:else if tab === "Publications"}
            <h3 class="panel-heading">Research &amp; Publications</h3>
            <div class="publication-grid">
              {#each info.publications as item}
                <article use:reveal class="resume-card">
                  <p class="card-date">{item.startDate}</p>
                  <h4>
                    <a href={item.url} target="_blank" rel="noreferrer"
                      >{item.title}</a
                    >
                  </h4>
                  <a
                    class="text-link"
                    href={item.url}
                    target="_blank"
                    rel="noreferrer">Read publication ↗</a
                  >
                </article>
              {/each}
            </div>
          {:else if tab === "Projects"}
            <h3 class="panel-heading">Selected Projects</h3>
            <div class="project-grid">
              {#each info.projects as item}
                <article use:reveal class="resume-card project-card">
                  <a
                    class="project-image"
                    href={item.url}
                    target="_blank"
                    rel="noreferrer"
                    ><img
                      src={item.thumbnail}
                      alt={`${item.title} preview`}
                      loading="lazy"
                    /></a
                  >
                  <div class="project-copy">
                    <h4>
                      <a href={item.url} target="_blank" rel="noreferrer"
                        ><img
                          class="company-icon product-icon"
                          src={item.thumbnail}
                          alt=""
                          aria-hidden="true"
                        />{item.title}</a
                      >
                    </h4>
                    <p class="card-description">{item.description}</p>
                    <ul class="tags" aria-label="Technologies">
                      {#each item.tags as tag}<li>{tag}</li>{/each}
                    </ul>
                  </div>
                </article>
              {/each}
            </div>
          {:else}
            <h3 class="panel-heading">Beyond the Code</h3>
            {#each info.hobbies as item}<article
                use:reveal
                class="resume-card hobby-card"
              >
                <video
                  controls
                  preload="metadata"
                  src={item.video}
                  aria-label="Classical piano performance"
                  ><track kind="captions" /></video
                >
                <div>
                  <p class="eyebrow">Music &amp; Creativity</p>
                  <h4>{item.title}</h4>
                  <p class="card-description">{item.description}</p>
                </div>
              </article>{/each}
          {/if}
        </div>
      {/each}
    </section>
  </main>
  <footer>
    <a class="wordmark" href="#biography">Toufik<span>.</span></a>
    <p>Architecting software. Creating music.</p>
    <a href="#biography">Back to top ↑</a>
  </footer>
</div>
