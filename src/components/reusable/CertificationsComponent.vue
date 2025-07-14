<script setup></script>

<template>
  <ul class="certs-container">
    <li>
      <time datetime="">2025</time>
      <p class="cert-title">Google UX Design Course</p>
      <p class="cert-info">Coursera</p>
    </li>
    <li>
      <time datetime="">2017</time>
      <p class="cert-title">JLPT N2 Certification</p>
      <p class="cert-info">Japan Foundation</p>
    </li>
  </ul>
</template>

<style scope>
.certs-container {
  display: flex;
  flex-direction: column;
  gap: 1rem;

  time {
    text-decoration: underline;
    color: #393e46;
    padding-left: 2px;
  }

  .cert-title {
    font-weight: bold;
    margin-top: 2px;
  }

  .cert-info {
    font-size: var(--size-small);
  }
}
</style>
