<script setup>
defineProps({
  url: String,
  jobTitle: String,
  jobDate: String,
  employerName: String,
  employerLocation: String,
  jobDescriptions: {
    type: Array,
    required: true,
  },
})
</script>

<template>
  <article class="work-experience-container">
    <div class="title-date-container">
      <p class="employer-name">
        <a v-if="url" :href="url" target="_blank" rel="noopener noreferrer">
          {{ employerName }}
        </a>
        <span v-else>
          {{ employerName }}
        </span>
      </p>
      <span class="job-date">{{ jobDate }}</span>
    </div>

    <div class="name-location-container">
      <h5 class="job-title">{{ jobTitle }}</h5>
      <p class="job-location">{{ employerLocation }}</p>
    </div>

    <ul class="job-description-container">
      <li v-for="(item, index) in jobDescriptions" :key="index" class="list-item-container">
        <i class="fa-solid fa-caret-right"></i>
        <span class="list-span-content">{{ item.bold }}</span>
        {{ item.detail }}
      </li>
    </ul>
  </article>
</template>

<style scope>
.work-experience-container {
  margin-top: 1rem;
  padding-right: 1rem;
}

.title-date-container {
  display: flex;
  justify-content: space-between;
  align-items: center;

  .employer-name {
    font-size: var(--size-reg);
    font-weight: bolder;
  }

  .job-date {
    font-size: var(--size-small);
    color: #393e46;
  }
}

.name-location-container {
  display: flex;
  justify-content: space-between;
  align-items: center;

  .job-title {
    letter-spacing: 1px;
    margin-top: 3px;
    font-size: var(--size-lg);
    font-weight: 300;
  }

  .job-location {
    font-size: var(--size-small);
    color: #393e46;
  }
}

.job-description-container {
  margin-top: 0.5rem;
  font-size: var(--size-reg);
  display: flex;
  flex-direction: column;
  gap: 0.2rem;

  i {
    color: #393e46;
  }
}

.list-span-content {
  font-weight: 600;
  margin-left: 5px;
}
</style>
