<script setup></script>

<template>
  <ul class="contact-info-container">
    <li><i class="fa-solid fa-envelope"></i>dev.jlagunas@gmail.com</li>
    <li><i class="fa-solid fa-phone"></i>619-903-9146</li>
    <li class="portfolio-link">
      <a href="https://juan-lagunas.com/#/" target="_blank" rel="noopener noreferrer">
        <i class="fa-solid fa-laptop"></i> See My Portfolio
      </a>
    </li>
    <li><i class="fa-solid fa-location-dot"></i>San Diego, CA</li>
  </ul>
</template>

<style scoped>
.contact-info-container {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

li {
  display: flex;
  gap: 8px;
}
</style>
