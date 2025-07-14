<script setup></script>

<template>
  <ul class="passion-container">
    <li>
      <time>2022</time>
      <p class="passion-title">Photography</p>
      <p class="passion-desc">Explore storytelling through composition, lighting, and editing.</p>
    </li>
    <li>
      <time>2024</time>
      <p class="passion-title">Digital Art</p>
      <p class="passion-desc">Create stylized graphics and minimalist design series</p>
    </li>
    <li>
      <time>2022</time>
      <p class="passion-title">UI Design</p>
      <p class="passion-desc">
        Build personal and experimental projects designed with visual design principles.
      </p>
    </li>
  </ul>
</template>

<style scoped>
.passion-container {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  li {
    time {
      margin-right: 5px;
      padding: 4px;
      text-decoration: underline;
      color: #393e46;
    }

    .passion-title {
      font-weight: bold;
      margin-top: 2px;
    }

    .passion-desc {
      font-size: var(--size-small);
    }
  }
}
</style>
