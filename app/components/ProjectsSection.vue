<script setup lang="ts">
import { studyProjects } from '~/data/portfolio'
</script>

<template>
  <section id="prosjekter" class="section">
    <div class="container">
      <p class="eyebrow">Prosjekter</p>
      <h2 class="section-title">Fra studietiden på Noroff</h2>
      <p class="section-lead">
        To prosjekter fra Noroff: en bookingside for overnatting og en nettbutikk. Du kan åpne hvert prosjekt og se
        koden på GitHub.
      </p>

      <ul class="grid">
        <li v-for="project in studyProjects" :key="project.slug">
          <ProjectCard :project="project" />
        </li>
      </ul>
    </div>
  </section>
</template>

<style scoped>
.grid {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 32px 24px;
  margin: 40px 0 0;
  padding: 0;
  list-style: none;
}

@media (min-width: 640px) {
  .grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>
