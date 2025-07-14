<script setup></script>

<template>
  <ul class="contact-info-container">
    <li><i class="fa-solid fa-envelope"></i>dev.jlagunas@gmail.com</li>
    <li><i class="fa-solid fa-phone"></i>619-903-9146</li>
    <li><i class="fa-solid fa-laptop"></i>My Portfolio</li>
    <li><i class="fa-solid fa-location-dot"></i>San Diego, CA</li>
  </ul>
</template>

<style scoped>
.contact-info-container {
  display: flex;
  flex-direction: column;
  gap: 5px;
  li {
    display: flex;
    align-items: center;
    i {
      font-size: var(--size-small);
      margin-right: 5px;
      color: #393e46;
    }
  }
}
</style>
