<script setup></script>

<template>
  <ul class="languages-container">
    <li>
      <p class="language">English</p>
      <p class="lang-fluency">Fluent</p>
    </li>
    <li>
      <p class="language">Spanish</p>
      <p class="lang-fluency">Fluent</p>
    </li>
    <li>
      <p class="language">Japanese</p>
      <p class="lang-fluency">Business</p>
    </li>
    <li>
      <p class="language">French</p>
      <p class="lang-fluency">Beginner</p>
    </li>
  </ul>
</template>

<style scope>
.languages-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  place-items: start;
  gap: 5px;
  li {
    .language {
      font-weight: bold;
    }
    .lang-fluency {
      font-size: var(--size-small);
      margin-top: 2px;
    }
  }
}
</style>
