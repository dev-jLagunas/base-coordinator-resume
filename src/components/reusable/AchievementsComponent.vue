<script setup></script>

<template>
  <ul class="achieve-container">
    <li>
      <time>2024</time>
      <p class="achieve-title">Self-Taught Front-End Developer</p>
      <p class="achieve-desc">
        Learned HTML, CSS, JavaScript, Typescript, Vue, & Angular through real-world projects.
      </p>
    </li>
    <li>
      <time>2021</time>
      <p class="achieve-title">Co-Founded Cafe in Japan</p>
      <p class="achieve-desc">
        Led business strategy, branding, operations, and customer experience.
      </p>
    </li>
    <li>
      <time>2017</time>
      <p class="achieve-title">Teacher of Distinction Award</p>
      <p class="achieve-desc">Recognized for student outcomes and curriculum innovation at AEON.</p>
    </li>
  </ul>
</template>

<style scope>
.achieve-container {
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

    .achieve-title {
      font-weight: bold;
      margin-top: 2px;
    }

    .achieve-desc {
      font-size: var(--size-small);
    }
  }
}
</style>
