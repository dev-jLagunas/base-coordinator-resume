<script setup></script>

<template>
  <header class="header-container">
    <div class="job-id-container">
      <h3 class="header-tagline">UX Designer</h3>
      <h3 class="header-tagline">Product Designer</h3>
    </div>
    <h1 class="header-title">Juan Lagunas</h1>
    <p class="header-intro-paragraph">
      Career-changer with a background in business ownership, systems, and customer experience, now
      focused on UX design that’s practical, scalable, and human-centered. Brings 3+ years of
      applied UX experience, including multilingual responsive sites, workflow systems, and
      brand-aligned design assets. Known for disciplined execution, cross-functional collaboration,
      and a deep commitment to clarity and continuous growth.
    </p>
  </header>
</template>

<style scoped>
.header-container {
  border-bottom: 2px solid var(--primary-color);
  padding-right: 1rem;

  .job-id-container {
    display: flex;
    gap: 0.5rem;
  }
}
.header-title {
  font-size: var(--size-xl-large);
  margin-bottom: 1rem;
}

.header-tagline {
  font-size: var(--size-medium);
  border: 2px solid var(--primary-color);
  margin-block: 1rem;
  width: fit-content;
  padding: 5px 10px;
}

.header-intro-paragraph {
  font-size: var(--size-reg);
  margin-bottom: 1rem;
}
</style>
