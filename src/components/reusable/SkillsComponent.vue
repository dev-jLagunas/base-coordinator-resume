<script setup></script>

<template>
  <ul class="skills-container">
    <li class="skill-wrapper"><i class="fa-solid fa-caret-right"></i>User Research</li>
    <li class="skill-wrapper"><i class="fa-solid fa-caret-right"></i>Information Architecture</li>
    <li class="skill-wrapper"><i class="fa-solid fa-caret-right"></i>Interaction Design</li>
    <li class="skill-wrapper"><i class="fa-solid fa-caret-right"></i>Wireframing</li>
    <li class="skill-wrapper"><i class="fa-solid fa-caret-right"></i>Front-end Development</li>
    <li class="skill-wrapper"><i class="fa-solid fa-caret-right"></i>Prototyping</li>
    <li class="skill-wrapper"><i class="fa-solid fa-caret-right"></i>Visual Design</li>
  </ul>
</template>

<style scope>
.skills-container {
  display: grid;
  grid-template-columns: 1fr;
  place-items: start;
  gap: 5px;
  margin-top: 1rem;

  .skill-wrapper {
    display: flex;
    align-items: center;
    gap: 5px;

    i {
      color: #393e46;
    }
  }
}
</style>
