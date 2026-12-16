<script setup>
import HeadingFlow from '../components/HeadingFlow.vue'

const skills = [
  { name: 'HTML', detail: 'Semantic page structure and form controls used across my websites.', },
  { name: 'CSS', detail: 'Responsive layouts and visual styling with Flexbox, Grid, and media queries.',  },
  { name: 'JavaScript', detail: 'Page interactions, filtering, sorting, themes, and favourites in my projects.', },
  { name: 'Vue 3', detail: 'Single-file components used in this portfolio, the marketplace, and the listings project.', },
  { name: 'Vue Router', detail: 'Page navigation in this portfolio and Vue projects.', },
  { name: 'Git and GitHub', detail: 'Version control and repositories for my projects.', },
  { name: 'Python', detail: 'Programming practice and the backend for the scraping dashboard.', },
  { name: 'Flask and REST APIs', detail: 'Building backend routes and serving data to a frontend.', },
  { name: 'Web scraping', detail: 'Collecting product data with Requests and BeautifulSoup.', },
  { name: 'SQLite', detail: 'Storing scraped items, history, and website data.', },
  { name: 'Pinia', detail: 'Managing shared state in the scraping dashboard.' },
  { name: 'Axios', detail: 'Making requests from a Vue frontend to backend API routes.', },
  { name: 'Three.js', detail: 'Creating interactive 3D scenes in the scraping dashboard.', },
  { name: 'Vite', detail: 'Running and building the Vue applications.', },
  { name: 'TypeScript', detail: 'Adding static typing to JavaScript for better code quality.', },
  { name: 'Node.js', detail: 'Running JavaScript on the server side for backend development.', },
  { name: 'Express.js', detail: 'Web application framework for building APIs and web servers.', },
]
</script>

<template>
  <section id="skills" class="inner-page page-wrap">
    <p class="eyebrow">Skills</p>
    <div v-reveal class="inner-heading">
      <HeadingFlow><h1>What I've used</h1></HeadingFlow>
      <p class="lead">A selection of the tools and technologies I've worked with across my projects.</p>
    </div>
    <div class="skills-list">
      <article v-for="(skill, index) in skills" :key="skill.name" v-reveal="index" class="skill-row">
        <h2>{{ skill.name }}</h2>
        <p>{{ skill.detail }}</p>
      </article>
    </div>
  </section>
</template>

<style scoped>
.skills-list { border-top: 1px solid var(--line); }
.skill-row {
  position: relative;
  min-height: 92px;
  display: grid;
  grid-template-columns: minmax(175px, .7fr) minmax(240px, 1.5fr);
  align-items: center;
  gap: 28px;
  border-bottom: 1px solid var(--line);
  transition: opacity .35s cubic-bezier(.22,1,.36,1);
}
.skill-row::after {
  content: "";
  position: absolute;
  inset: auto 0 -1px;
  height: 1px;
  background: var(--gold);
  transform: scaleX(0);
  transform-origin: left center;
  transition: transform .55s cubic-bezier(.22,1,.36,1);
}
.skill-row h2 {
  margin: 0;
  font: 500 19px var(--display);
  transition: transform .4s cubic-bezier(.22,1,.36,1);
}
.skill-row p { max-width: 470px; margin: 0; color: var(--text-body); font-size: 12px; line-height: 1.65; }
@media (hover: hover) and (pointer: fine) {
  .skills-list:hover .skill-row:not(:hover) { opacity: .45; }
  .skill-row:hover::after { transform: scaleX(1); }
  .skill-row:hover h2 { transform: translateX(8px); }
}
@media (max-width: 800px) {
  .skill-row { grid-template-columns: 1fr; gap: 6px 18px; min-height: 0; padding: 17px 0; }
  .skill-row h2 { font-size: 18px; }
}
@media (prefers-reduced-motion: reduce) {
  .skill-row, .skill-row::after, .skill-row h2 { transition: none; }
  .skills-list:hover .skill-row:not(:hover) { opacity: 1; }
}
</style>
